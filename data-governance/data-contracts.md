# Data Contracts

- **Name Accountable Owners**: Record the business owner, engineering contact, access approver, and support channel so consumers know who resolves questions and incidents.

- **Version the Agreement**: Keep the contract beside the pipeline and review changes with consumers. The [Open Data Contract Standard](https://github.com/bitol-io/open-data-contract-standard) covers schema, quality, ownership, support, and service expectations.

- **Define Grain and Meaning**: State what one row represents, keys, types, and nullability. For `orders`, specify whether `amount` includes tax and identify its currency; matching types cannot prevent conflicting interpretations.

- **Make Expectations Testable**: Agree refresh deadlines and quality rules, then connect them to [quality checks](../data-quality/README.md) and the [operating runbook](../data-operations/README.md) so failures reach an owner.

- **Check Compatibility Before Deployment**: Test affected consumers as well as schemas. [Confluent compatibility rules](https://docs.confluent.io/cloud/current/sr/fundamentals/schema-evolution.html) depend on format and compatibility mode; registry acceptance does not establish unchanged business meaning.

- **Roll Out Renames Gradually**: To replace `customer_name` with `display_name`, publish both, backfill the new field, migrate consumers, and test reports. Remove the old field after the agreed deprecation window and confirmed migration.

- **Track Consumers and Copies**: Maintain source-to-table-to-report lineage alongside ownership and definitions; [Purview planning guidance](https://learn.microsoft.com/en-us/purview/data-governance-plan) discusses these catalog responsibilities. Record permitted uses, retention, and deletion responsibilities; verify enforcement across copies and exports with [access controls](../data-security/README.md).
