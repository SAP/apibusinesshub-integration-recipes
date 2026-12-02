# SAP Field Service and Asset Management Integration with SAP Signavio Process Intelligence 

\| [Recipes by Topic](../../readme.md ) \| [Recipes by Author](../../author.md ) \| [Request Enhancement](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,enhancement&template=recipe-request.md&title=Improve%20SAP%20Field%20Service%20and%20Asset%20Management%20Integration%20with%20SAP%20Signavio%20Process%20Intelligence) \| [Report a bug](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,bug&template=bug_report.md&title=Issue%20with%20SAP%20Field%20Service%20and%20Asset%20Management%20Integration%20with%20SAP%20Signavio%20Process%20Intelligence)\| [Fix documentation](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,documentation&template=bug_report.md&title=Docu%20fix%20SAP%20Field%20Service%20and%20Asset%20Management%20Integration%20with%20SAP%20Signavio%20Process%20Intelligence) \| 

 ![SAP Business Accelerator Hub](https://github.com/SAPAPIBusinessHub.png?size=50 ) | [SAP Business Accelerator Hub](https://api.sap.com/allcommunity) | 
 ----|----| 

Automated extraction of SAP Field Service and Asset Management data into SAP Process Intelligence.

<p>This integration package connects SAP Field Service and Asset Management (FSA) with SAP Process Intelligence (Signavio PINT) to enable process mining on field service data. It extracts business objects from the FSM Cloud API, converts them into structured CSV format, and loads them into SAP Process Intelligence as dedicated data tables.</p>
<p>The package is built around a central Orchestrator iFlow that reads the active DTO configuration at runtime, validates it, and invokes the Data Extractor for each configured FSM data object. Configuration is managed entirely through two Value Mappings: the DTO Registry, which defines which data objects are active and how they are extracted, and the Field Configuration Value Mapping, which defines the fields and data types per object. Shared Groovy logic is provided through a Script Collection that requires no modification.</p>
<p>Three extraction modes are supported: an initial full load to populate SAP Process Intelligence for the first time, an incremental delta load for scheduled ongoing replication, and a range-based extraction for backfilling or reprocessing specific time windows. The last successful run timestamp is persisted per data object in Global Variables to support accurate delta processing across runs.</p>
<p>An optional Error Notification Sender can be configured to send email alerts when one or more extractions fail within a run, without interrupting the remaining extractions.</p>

[Download the integration package](SAPFieldServiceManagementIntegrationwithSAPSignavioProcessIntelligence.zip)\
[View package on the SAP Business Accelerator Hub](https://api.sap.com/package/SAPFieldServiceManagementIntegrationwithSAPSignavioProcessIntelligence)\
[View documentation](SAPFieldServiceManagementIntegrationwithSAPSignavioProcessIntelligence.pdf)\
[View high level effort](effort.md)
## Integration flows
### Script Collection for SAP Field Service and Asset Management Integration with SAP Signavio Process Intelligence 
This is the script collection which contains all the script used in the package. \
 ![input-image](Script_Collection_for_SAP_Field_Service_Management_Integration_with_SAP_Signavio_Process_Intelligence.png)
### SAP Field Service and Asset Management Orchestrator 
This is the entry point integration flow for the whole integration process. \
 ![input-image](SAP_Field_Service_Management_Orchestrator.png)
### SAP Field Service and Asset Management Data Extractor 
This is the data extractor to fetch records from the SAP FSM Cloud API, and pushes them to SAP Process Intelligence. \
![input-image](SAP_Field_Service_Management_Data_Extractor_1.png)
![input-image](SAP_Field_Service_Management_Data_Extractor_2.png)
![input-image](SAP_Field_Service_Management_Data_Extractor_3.png)
![input-image](SAP_Field_Service_Management_Data_Extractor_4.png)
### SAP Field Service and Asset Management DTO Registry Value Mapping 
This is the value mapping used to store active DTO list and per-DTO configuration (version, table name, primary keys). \
 ![input-image](DTO_Registry_Value_Mapping.png)
### Error Notification Sender for SAP Field Service and Asset Management Integration with SAP Signavio Process Intelligence 
This is the error notification integration flow to send notification through email. \
 ![input-image](Error_Notification_Sender_for_SAP_Field_Service_Management_Integration_with_SAP_Signavio_Process_Intelligence.png)
### Value Mapping Configuration Validator 
This is the configuration validator to read both Value Mappings at runtime and verifiy them. \
 ![input-image](Value_Mapping_Configuration_Validatior.png)
### SAP Field Service and Asset Management Configuration Value Mapping for Signavio Process Intelligence Integration 
This is the value mapping used to maintain all field definitions and data types. \
 ![input-image](Fieldname_Datatype_Value_Mapping_for_SAP_Signavio_Process_Intelligence_Tables.png)