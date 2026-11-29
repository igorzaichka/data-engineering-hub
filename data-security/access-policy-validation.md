# Validate Allowed and Denied Access

Scope: Snowflake Enterprise Edition or higher, rolling SQL documentation reviewed 2026-11-16. Examples are source-checked, unexecuted; all records are synthetic. Extend the [access basics](./data-access-best-practices.md) with assertions against rows, columns, and exports.

- **Isolate the fixture**: An administrator prepares an empty `DEH_TEST.SECURITY` schema, warehouse `DEH_TEST_WH`, and dedicated user `DEH_CONSUMER` with no additional grants. Run setup with privileges to create, attach, and grant policies; never give the consumer the setup role.

## Fixture

```sql
CREATE ROLE DEH_READ;
CREATE ROLE DEH_EU;
CREATE ROLE DEH_US;
CREATE ROLE DEH_LEAD;
CREATE ROLE DEH_UNMASK;
CREATE ROLE DEH_EMPTY;
CREATE ROLE DEH_NOSELECT;
GRANT ROLE DEH_READ TO ROLE DEH_EU;
GRANT ROLE DEH_READ TO ROLE DEH_US;
GRANT ROLE DEH_READ TO ROLE DEH_EMPTY;
GRANT ROLE DEH_EU TO ROLE DEH_LEAD;
GRANT ROLE DEH_EU TO USER DEH_CONSUMER;
GRANT ROLE DEH_US TO USER DEH_CONSUMER;
GRANT ROLE DEH_LEAD TO USER DEH_CONSUMER;
GRANT ROLE DEH_UNMASK TO USER DEH_CONSUMER;
GRANT ROLE DEH_EMPTY TO USER DEH_CONSUMER;
GRANT ROLE DEH_NOSELECT TO USER DEH_CONSUMER;

CREATE TABLE DEH_TEST.SECURITY.ORDERS
  (id NUMBER, region VARCHAR, amount NUMBER, email VARCHAR);
INSERT INTO DEH_TEST.SECURITY.ORDERS VALUES
  (1, 'EU', 10, 'eu@example.invalid'),
  (2, 'US', 20, 'us@example.invalid');
CREATE ROW ACCESS POLICY DEH_TEST.SECURITY.REGION_FILTER
  AS (region VARCHAR) RETURNS BOOLEAN ->
    (region = 'EU' AND IS_ROLE_IN_SESSION('DEH_EU')) OR
    (region = 'US' AND IS_ROLE_IN_SESSION('DEH_US'));
CREATE MASKING POLICY DEH_TEST.SECURITY.EMAIL_MASK
  AS (email VARCHAR) RETURNS VARCHAR ->
    CASE WHEN IS_ROLE_IN_SESSION('DEH_UNMASK') THEN email
         ELSE '***' END;
ALTER TABLE DEH_TEST.SECURITY.ORDERS
  ADD ROW ACCESS POLICY DEH_TEST.SECURITY.REGION_FILTER ON (region);
ALTER TABLE DEH_TEST.SECURITY.ORDERS MODIFY COLUMN email
  SET MASKING POLICY DEH_TEST.SECURITY.EMAIL_MASK;

GRANT USAGE ON WAREHOUSE DEH_TEST_WH TO ROLE DEH_READ;
GRANT USAGE ON DATABASE DEH_TEST TO ROLE DEH_READ;
GRANT USAGE ON SCHEMA DEH_TEST.SECURITY TO ROLE DEH_READ;
GRANT SELECT ON TABLE DEH_TEST.SECURITY.ORDERS TO ROLE DEH_READ;
GRANT USAGE ON WAREHOUSE DEH_TEST_WH TO ROLE DEH_NOSELECT;
GRANT USAGE ON DATABASE DEH_TEST TO ROLE DEH_NOSELECT;
GRANT USAGE ON SCHEMA DEH_TEST.SECURITY TO ROLE DEH_NOSELECT;
```

- **Assert the hierarchy**: [IS_ROLE_IN_SESSION](https://docs.snowflake.com/en/sql-reference/functions/is_role_in_session) includes inherited active roles. [CURRENT_ROLE](https://docs.snowflake.com/en/sql-reference/functions/current_role) identifies the primary role; equality with `DEH_EU` would miss `DEH_LEAD`. `DEH_UNMASK` grants no region by itself.

## Consumer assertions

Expected matrix for `SELECT id, region, amount, email`; denied regions produce no row. Every allowed region exposes `id`, `region`, and `amount` unchanged.

| Primary role | Secondary setting | EU row | US row | Email on visible rows |
| --- | --- | --- | --- | --- |
| DEH_EU | NONE | Allowed: 1 | Denied | Masked: `***` |
| DEH_US | NONE | Denied | Allowed: 2 | Masked: `***` |
| DEH_LEAD | NONE | Inherited: 1 | Denied | Masked: `***` |
| DEH_EMPTY | NONE | Denied | Denied | No rows |
| DEH_NOSELECT | NONE | Query denied | Query denied | No result |
| DEH_EU | ALL | Allowed: 1 | Allowed: 2 | Unmasked, via DEH_UNMASK |

- **Execute as the consumer**: Sign in as `DEH_CONSUMER`; repeat this block for each primary role and setting above. Capture [CURRENT_SECONDARY_ROLES](https://docs.snowflake.com/en/sql-reference/functions/current_secondary_roles), query ID, and engine version alongside results. `ALL` intentionally activates the consumer's other grants and demonstrates expanded access.

```sql
USE ROLE DEH_EU;
USE SECONDARY ROLES NONE;
USE WAREHOUSE DEH_TEST_WH;
SELECT CURRENT_USER(), CURRENT_ROLE(), CURRENT_SECONDARY_ROLES(), CURRENT_VERSION();
SELECT id, region, amount, email
FROM DEH_TEST.SECURITY.ORDERS ORDER BY id;
```

- **Compare the exported artifact**: Download that SELECT's result as CSV from the same consumer session and inspect the file. The EU/NONE expected content is below; EU/ALL instead returns both original emails. Retain actual results separately from these expectations; authorized unmasked exports contain the original values.

```csv
ID,REGION,AMOUNT,EMAIL
1,EU,10,***
```

- **Use simulation for diagnosis**: [POLICY_CONTEXT](https://docs.snowflake.com/en/sql-reference/functions/policy_context) simulates policy context; set activated-role arguments explicitly when testing hierarchy. It requires policy/object privileges and does not establish consumer login, effective grants, client role activation, or exported contents. A simulated match cannot replace the actual SELECT and file comparison.
