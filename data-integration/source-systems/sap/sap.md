# SAP

[SAP](https://www.sap.com/) is System Applications and Products in Data Processing. It develops enterprise software to manage business operation and customer relations.
Products that most likely need to be integrated with:

1. SAP R/3 (the "R" was for "Real-time data processing" and "3" was for "3-tier": 1) database, 2) application server, and 3) client (SAPgui)). Legacy technology.
2. SAP ECC - ERP Central Component, include several modules for different Business Processes. Successor of SAP R/3, legacy technology.
3. [SAP S/4HANA](https://www.sap.com/products/erp/s4hana.html) - enterprise resource planning software for large enterprises. It is the successor to both SAP R/3 and SAP ECC\ERP, and is optimized for SAP's in-memory database SAP HANA.
4. [SAP BW](https://help.sap.com/doc/saphelp_nw74/7.4.16/en-US/b2/e50138fede083de10000009b38f8cf/content.htm?no_cache=true) - Business Warehouse solution to integrate, transform, and consolidate business information from SAP applications and external data sources.

## Methods to connect for Data Extraction

The main struggle is to extract the Delta/Increment from the objects in SAP because no timestamp column available by default. The available methods of data extraction and combination of them highly depends on the version of the SAP source system component that is used to support the required capabilities:

1. [SAP SLT](https://www.sap.com/products/technology-platform/landscape-replication-server.html) - Landscape Transformation Replication Server that allows real-time replication of data from SAP or third-party systems to SAP HANA, DB2, MSSQL, Oracle, Sybase SE databases. Replication timestamp will be added during the replication to get the Delta\Increment.
2. [SAP ODP Framework](https://help.sap.com/docs/SAP_BW4HANA/107a6e8a38b74ede94c833ca3b7b6f51/c6afacb707764885a6fb62f511c24f34.html) - Operational Data Provisioning allows to utilize [Change data capture (CDC)](https://help.sap.com/docs/SAP_DATA_SERVICES/ec06fadc50b64b6184f835e4f0e1f52f/1752bddf523c45f18ce305ac3bcd7e08.html?q=change%20data%20capture) mechanism and identify Delta data changes that can be consumed from the operation queue by the [Ingestion tools](https://learn.microsoft.com/en-us/azure/data-factory/sap-change-data-capture-introduction-architecture).
3. [SAP Connector for Microsoft .NET](https://support.sap.com/en/product/connectors/msnet.html) - The package supports BAPIs and remotely-enabled function modules calls from .NET to SAP Systems as well as outbound calls from SAP Systems to .NET applications. Supports copying data from transparent table, a pooled table, a clustered table, and a view
[(example)](https://learn.microsoft.com/en-us/azure/data-factory/connector-sap-table?tabs=data-factory), but will not allow to identify the Delta/Increment.
4. [SAP JCo](https://support.sap.com/en/product/connectors/jco.html) - SAP Java Connector enables a Java application to communicate with SAP systems via SAP's RFC protocol, supports both communication directions: inbound Remote Function Calls (Java calls ABAP) as well as outbound Remote Function Calls (ABAP calls Java)
5. [SAP NetWeaver RFC](https://support.sap.com/en/product/connectors/nwrfcsdk.html) - NetWeaver Remote Function Call offers a C/C++ interface for connecting to SAP systems, allows to develop programs that call ABAP functionality (RFC clients) as well as programs that can be called from ABAP (RFC servers).
6. [SAP DI](https://www.sap.com/products/technology-platform/data-intelligence/technical-information.html) - Data Intelligence Operators allows to read the SAP object data, identify [delta via replicator](https://help.sap.com/docs/data-intelligence-cloud/repository-objects-reference-97fce0b6d93e490fadec7e7021e9016e/table-replicator-v4?locale=en-US). A [Graphs](https://help.sap.com/docs/data-intelligence-cloud/repository-objects-reference-97fce0b6d93e490fadec7e7021e9016e/sap-data-intelligence-graphs?locale=en-US) allows to connect SAP DI operators write Delta to the required destination.
7. [Custom OData connector using ABAP code](https://community.sap.com/t5/technology-blogs-by-members/introduction-to-odata-and-how-to-implement-them-in-abap/ba-p/13474383) - Open Data Protocol (OData) is the current default way to communicate with SAP backend. The SAP OData adapter provides OData client access to the OData service provider and its data and metadata, custom solution can be implemented via OData services in an SAP ABAP-based backend system to extract the data.
8. [Third party tools - BryteFlow](https://bryteflow.com/sap-s-4-hana-overview-and-5-ways-to-extract-s-4-erp-data/) - allows to use custom solution for the specific cases.

## Links

1. Documentation - <https://help.sap.com/docs/>
2. Learning - <https://help.sap.com/learning-journeys/overview>
3. Support - <https://support.sap.com/en/index.html>
