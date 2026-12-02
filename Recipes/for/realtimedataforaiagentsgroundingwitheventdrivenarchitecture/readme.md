# Real-time data for AI agents: Grounding with event-driven architecture 

\| [Recipes by Topic](../../readme.md ) \| [Recipes by Author](../../author.md ) \| [Request Enhancement](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,enhancement&template=recipe-request.md&title=Improve%20Real-time%20data%20for%20AI%20agents:%20Grounding%20with%20event-driven%20architecture) \| [Report a bug](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,bug&template=bug_report.md&title=Issue%20with%20Real-time%20data%20for%20AI%20agents:%20Grounding%20with%20event-driven%20architecture)\| [Fix documentation](https://github.com/SAP-samples/cloud-integration-flow/issues/new?assignees=&labels=Recipe%20Fix,documentation&template=bug_report.md&title=Docu%20fix%20Real-time%20data%20for%20AI%20agents:%20Grounding%20with%20event-driven%20architecture) \| 

 ![SAP Business Accelerator Hub](https://github.com/SAPAPIBusinessHub.png?size=50 ) | [SAP Business Accelerator Hub](https://api.sap.com/allcommunity) | 
 ----|----| 

Learn how to build an event-driven integration scenario using SAP Integration Suite and advanced event mesh for real-time AI grounding.

<p>This package provides a ready-to-use implementation of a real-time AI grounding scenario using an event-driven architecture. It combines SAP Integration Suite, SAP Integration Suite advanced event mesh, SAP AI Core, and SAP HANA Cloud Vector DB to continuously feed structured enterprise data into a vector database — empowering AI agents with accurate, up-to-date business context.</p>
<p><strong>Business Scenario</strong></p>
<p>AI agents rely on grounding to connect their abstract knowledge to specific, real-world enterprise data — reducing hallucinations and improving the accuracy of responses. While AI grounding is commonly applied to unstructured documents, this package extends the concept to structured, transactional business objects such as sales orders and support cases. By embedding key attributes of these objects into a vector database in real time — triggered by business events — AI agents always have access to the latest enterprise context when generating responses or taking decisions.</p>
<p><strong>How it works (E2E)</strong></p>
<p>Phase 1 — Real-time grounding (event-driven data ingestion):</p>
<ol>
<li>A new Sales Order is created in SAP S/4HANA Cloud. The system publishes the event via REST to SAP Advanced Event Mesh (AEM) on topic <code>sap/s4/beh/salesorder/v1/SalesOrder/Created/v1</code>.</li>
<li>A new Support Case is created in SAP Service Cloud Version 2. The event is published to AEM on topic <code>servicecloud/supportcase/created</code>. The same pattern works for non-SAP sources such as ServiceNow.</li>
<li>Two integration flows in Cloud Integration subscribe to these events via the AEM sender adapter (Solace SMF protocol). Each flow performs a detail lookup to the respective backend system (OData V4 for S/4HANA, REST for Service Cloud V2), transforms the payload using reusable message mappings, and converts it to JSON.</li>
<li>The JSON payload is sent to SAP AI Core to generate vector embeddings using the <code>text-embedding-3-small</code> model.</li>
<li>The embeddings are inserted into SAP HANA Cloud Vector DB via JDBC — building a continuously updated, semantically searchable knowledge base of live enterprise data.</li>
</ol>
<p>Phase 2 — AI-assisted customer meeting preparation (Joule):</p>
<ol>
<li>A Customer Success Manager enters a prompt into the Joule-powered digital assistant asking for a meeting preparation summary for a specific customer.</li>
<li>A Joule Skill triggers an integration flow in Cloud Integration via SAP Build Process Automation Actions.</li>
<li>The integration flow converts the prompt into a vector embedding using the same <code>text-embedding-3-small</code> model.</li>
<li>It queries SAP HANA Cloud Vector DB for the top cosine-similarity matches among that customer's sales orders and support tickets.</li>
<li>The retrieved records are passed as grounding context to <code>gpt-4.1</code> via SAP AI Core (AI Adapter). The LLM generates a concise summary of recent activity and relevant talking points, which are returned to Joule and presented to the CSM.</li>
</ol>
<p><strong>Included Artifacts</strong></p>
<ul>
<li>IFlow: Sales Order Event to Hana Vector DB for AI Grounding — subscribes to S/4HANA Sales Order events via AEM, enriches via OData V4, generates embeddings, stores in HANA Cloud Vector DB</li>
<li>IFlow: Support Case Event to Hana Vector DB for AI Grounding — subscribes to Service Cloud V2 Support Case events via AEM, enriches via REST, generates embeddings, stores in HANA Cloud Vector DB</li>
<li>IFlow: Joule Skill Prompt to GenAI Summarization with Vector Grounding — HTTP API for Joule Skills; converts prompt to embedding, runs cosine-similarity search, returns LLM-generated summary grounded in enterprise data</li>
<li>Message Mapping: MM_SalesOrder_S4Hana_to_HanaVectorDB — transforms S/4HANA OData V4 Sales Order response into optimized vector storage format</li>
<li>Message Mapping: MM_SupportCase_ServiceCloud_to_HanaVectorDB — transforms Service Cloud V2 Support Case response into optimized vector storage format</li>
</ul>
<p><strong>Prerequisites</strong></p>
<ul>
<li>SAP Integration Suite (Cloud Integration capability)</li>
<li>SAP Integration Suite, advanced event mesh — two queues configured for Sales Order and Support Case topics</li>
<li>SAP AI Core — embedding model (<code>text-embedding-3-small</code>) and LLM (<code>gpt-4.1</code>) deployed via SAP AI Launchpad</li>
<li>SAP HANA Cloud — Vector Engine enabled, target table provisioned</li>
<li>SAP S/4HANA Cloud and/or SAP Service Cloud Version 2 as event sources (preconfigured for event publishing to AEM)</li>
<li>SAP Joule / SAP Build Process Automation — for the Joule Skill integration (optional, required for Phase 2 only)</li>
</ul>

[Download the integration package](RealtimedataforAIagentsGroundingwitheventdrivenarchitecture.zip)\
[View package on the SAP Business Accelerator Hub](https://api.sap.com/package/RealtimedataforAIagentsGroundingwitheventdrivenarchitecture)\
[View documentation](RealtimedataforAIagentsGroundingwitheventdrivenarchitecture.pdf)\
[View high level effort](effort.md)
## Integration flows
### Support Case Event to Hana Vector DB for AI Grounding - Solution 
This integration flow subscribes to ServiceNow Support Incident event, transforms them into vector embeddings, and stores them in a SAP Hana Cloud Vector DB to provide grounding data for AI agents, enabling accurate, context-aware insights and responses. \
 ![input-image](Support_Case_Event_to_Hana_Vector_DB_for_AI_Grounding_-_Solution.png)
### MM_SupportCase_ServiceCloud_to_HanaVectorDB 
Reusable message mapping to transform Support Case from SAP Service Cloud V2 into optimized format for storage in SAP Hana Cloud Vector DB. \
 ![input-image](MM_SupportCase_ServiceCloud_to_HanaVectorDB.png)
### MM_SalesOrder_S4Hana_to_HanaVectorDB 
Reusable message mapping to transform Sales Order from SAP S/4Hana into optimized format for storage in SAP Hana Cloud Vector DB. \
 ![input-image](MM_SalesOrder_S4Hana_to_HanaVectorDB.png)
### Sales Order Event to Hana Vector DB for AI Grounding - Solution 
This integration flow subscribes to SAP S/4 Hana Sales Order event, transforms them into vector embeddings, and stores them in a SAP Hana Cloud Vector DB to provide grounding data for AI agents, enabling accurate, context-aware insights and responses. \
 ![input-image](Sales_Order_Event_to_Hana_Vector_DB_for_AI_Grounding_-_Solution.png)
### Joule Skill Prompt to GenAI Summarization with Vector Grounding 
This integration flow exposes an API for Joule Skills to request prompt-based summarization via SAP GenAI Core. It ensures responses are accurate and grounded in enterprise data by retrieving relevant embeddings from SAP HANA Cloud Vector DB. \
 ![input-image](Joule_Skill_Prompt_to_GenAI_Summarization_with_Vector_Grounding.png)