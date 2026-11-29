# Known Issues and Behaviors

Links:
[fabric-known-issues](https://learn.microsoft.com/en-us/fabric/get-started/fabric-known-issues)
[ADF Issues](https://github.com/Azure/Azure-DataFactory/issues)

1. A variable as an iterator within an Until or ForEach activity. In a Set variable activity, you can't reference the variable being set in the value field, that is, no self-referencing.

    __Possible Solutions__:

    To work around this [limitation](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-set-variable-activity#incrementing-a-variable), set a temporary variable and then create a second Set variable activity for the primary variable. Order the activities with a success dependency; this solves self-reference only, not parallel iteration isolation.

2. ForEach activity [limitations:](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-for-each-activity#limitations-and-workarounds)
    - Can't nest a ForEach loop inside another ForEach loop (or an Until loop)
    - Maximum batchCount of 50 for parallel processing, and a maximum of 100,000 items
    - Variables, including temporary variables, are shared within a pipeline run; parallel iterations can overwrite a filename or lose counter updates.
    - Failure example (two items, `isSequential: false`): A sets `filename = a.csv`; B sets `filename = b.csv`; A reads `filename` and copies `b.csv`; B reads `filename` and also copies `b.csv`. This is one possible interleaving, not a guaranteed order.

    __Possible Solutions__:

    Design a two-level pipeline where the outer pipeline iterates over an inner pipeline for nesting or larger collections. For parallel work, use `@item()` directly in the consuming activity, or pass it to each [child pipeline](https://learn.microsoft.com/en-us/azure/data-factory/control-flow-execute-pipeline-activity) as a parameter instead of mutating a parent variable.

    ```text
    ForEach items: ["a.csv", "b.csv"], isSequential: false
    Execute Pipeline parameters: filename = @item()
    Child String parameter: filename; consumer uses @pipeline().parameters.filename
    Expected child inputs: a.csv and b.csv, one per run, in either order
    ```

    Alternatively, set `isSequential: true` and order Set Variable before its consumer; expected consumed values are `a.csv`, then `b.csv`. Review scope: Azure Data Factory V2, pipeline [REST API 2018-06-01](https://learn.microsoft.com/en-us/rest/api/datafactory/pipelines/create-or-update?view=rest-datafactory-2018-06-01), 2026-11-16. Examples assume independent file work and no shared sink conflict; source-checked, unexecuted in ADF.

3. [New Salesforce Connector](https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce?tabs=data-factory#differences-between-salesforce-and-salesforce-legacy) - Unable to establish connection to the Salesforce environment using provided client id and client secret, please verify the details. Error message: {"error":"invalid_grant","error_description":"no client credentials user enabled"}
__Possible Solutions__:

- The Salesforce V2 connector supports only `OAuth2ClientCredentials`; it does not accept a user name, password or security token. Configure a Salesforce app with the [OAuth 2.0 client credentials flow](https://help.salesforce.com/s/articleView?id=sf.connected_app_client_credentials_setup.htm&type=5), as listed in the connector [prerequisites](https://learn.microsoft.com/en-us/azure/data-factory/connector-salesforce#prerequisites) and the [troubleshooting guide](https://learn.microsoft.com/en-us/azure/data-factory/connector-troubleshoot-salesforce#error-code-salesforceoauth2clientcredentialfailure):
  - Enable the client credentials flow and set its "Run As" user to a dedicated integration user with the API Only permission and only the object access the pipeline needs; `no client credentials user enabled` means this user is missing.
  - Grant that user's profile or permission set access to the app under its OAuth policies.
  - Store the client secret in Azure Key Vault and reference it from the linked service; do not enable the org-wide username-password OAuth flow, which this connector does not use.
