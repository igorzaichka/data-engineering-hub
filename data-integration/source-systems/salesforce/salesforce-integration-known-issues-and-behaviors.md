# Known Issues and Behaviors

1. Object timestamps do not get updated for the Formula field (or any Read-only field types) when:
    - The definitions of the Formula are altered.
    - The results of the Formula change based on modifications in the source object values.
Roll-up summary and Formula field difference:
    - The roll-up summary field performs operations like count, sum, max and min on the set of child records and returns a value. However, the formula field is used to perform arithmetical logical operations in a single record associated with it. It cannot perform the operation as rollup summary do.
    - Formula field can be used in any type of relationship but rollup summary requires master-detail relationship only.
    - Formula field and roll-up summary both are read-only fields but roll-up summary stores data in the object and formula field don't store data in the object it’s a runtime operation whenever we call record from the database the formula field always evaluate the related data in the associated field in runtime and return a value.
__Possible Solutions__:
    - Execute a full table reload in the target system.
    - Reimplement or [replicate](https://www.fivetran.com/blog/automatically-sync-formula-field-values-in-salesforce) the Formula field in the target system.
    - Implement custom Ingestion pipeline to query the relation between objects based on the formula field logic and use SystemModStamp from the related tables to identify Increment - changes in the SystemModStamp for the field in the related table:
  
    ```SQL
    SELECT fields(all) FROM table 
    WHERE SystemModStamp > timestamp_value 
        OR Relation__r.SystemModStamp > timestamp_value --relation should exists in Salesforce for the related field in the formula
    ```

    To get the Formula calculation and extract the Relation (__r) you can use the Metadata information for the required column

    ```SQL
    SELECT Metadata FROM FieldDefinition
    WHERE EntityDefinition.QualifiedApiName ='[ObjectAPIName]' AND QualifiedApiName = '[ColumnWithFormulaAPIName]'
    ```

2. Rows can be permanently deleted from the system without updating the IsDeleted field and without being moved to the recycle bin.
__Possible Solutions__:
    Implement a separate, scheduled Quality pipeline to retrieve primary key fields from both the source and target systems and compare them: if a row exists in the target system but not in the source system, delete it (or mark it as deleted) in the target system.
