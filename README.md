## flowhunt@3.19.1

This generator creates TypeScript/JavaScript client that utilizes [axios](https://github.com/axios/axios). The generated Node module can be used in the following environments:

Environment
* Node.js
* Webpack
* Browserify

Language level
* ES5 - you must have a Promises/A+ library installed
* ES6

Module system
* CommonJS
* ES6 module system

It can be used in both TypeScript and JavaScript. In TypeScript, the definition will be automatically resolved via `package.json`. ([Reference](https://www.typescriptlang.org/docs/handbook/declaration-files/consumption.html))

### Building

To build and compile the typescript sources to javascript use:
```
npm install
npm run build
```

### Publishing

First build the package then run `npm publish`

### Consuming

navigate to the folder of your consuming project and run one of the following commands.

_published:_

```
npm install flowhunt@3.19.1 --save
```

_unPublished (not recommended):_

```
npm install PATH_TO_GENERATED_PACKAGE --save
```

### Documentation for API Endpoints

All URIs are relative to *https://api.flowhunt.io*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AIProjectsLibraryApi* | [**getAiProjectsTemplate**](docs/AIProjectsLibraryApi.md#getaiprojectstemplate) | **GET** /v2/ai_projects_library/templates/{template_id} | Get Ai Projects Template
*AIProjectsLibraryApi* | [**listAiProjectsTemplates**](docs/AIProjectsLibraryApi.md#listaiprojectstemplates) | **GET** /v2/ai_projects_library/templates | List Ai Projects Templates
*AIStudioLibraryApi* | [**getAiStudioTemplate**](docs/AIStudioLibraryApi.md#getaistudiotemplate) | **GET** /v2/ai_studio_library/templates/{template_id} | Get Ai Studio Template
*AIStudioLibraryApi* | [**listAiStudioTemplates**](docs/AIStudioLibraryApi.md#listaistudiotemplates) | **GET** /v2/ai_studio_library/templates | List Ai Studio Templates
*AgentGridsApi* | [**createAgentGrid**](docs/AgentGridsApi.md#createagentgrid) | **POST** /v2/agent_grids/ | Create a Flow Table
*AgentGridsApi* | [**deleteAgentGrid**](docs/AgentGridsApi.md#deleteagentgrid) | **DELETE** /v2/agent_grids/{agent_grid_id} | Delete a Flow Table
*AgentGridsApi* | [**deleteAgentGridRow**](docs/AgentGridsApi.md#deleteagentgridrow) | **DELETE** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Delete a row
*AgentGridsApi* | [**getAgentGrid**](docs/AgentGridsApi.md#getagentgrid) | **GET** /v2/agent_grids/{agent_grid_id} | Get a Flow Table
*AgentGridsApi* | [**getAgentGridPreview**](docs/AgentGridsApi.md#getagentgridpreview) | **GET** /v2/agent_grids/{agent_grid_id}/preview | Get Flow Table preview
*AgentGridsApi* | [**getImportStatus**](docs/AgentGridsApi.md#getimportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/import-status/{import_id} | Get import status
*AgentGridsApi* | [**importAgentGridCsv**](docs/AgentGridsApi.md#importagentgridcsv) | **POST** /v2/agent_grids/{agent_grid_id}/import-csv | Import CSV
*AgentGridsApi* | [**insertRow**](docs/AgentGridsApi.md#insertrow) | **POST** /v2/agent_grids/{agent_grid_id}/rows | Insert a row
*AgentGridsApi* | [**insertRowsBulk**](docs/AgentGridsApi.md#insertrowsbulk) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk | Bulk insert rows
*AgentGridsApi* | [**listAgentGrids**](docs/AgentGridsApi.md#listagentgrids) | **GET** /v2/agent_grids/ | List all Flow Tables
*AgentGridsApi* | [**searchAgentGrids**](docs/AgentGridsApi.md#searchagentgrids) | **POST** /v2/agent_grids/search | Search Flow Tables
*AgentGridsApi* | [**searchRows**](docs/AgentGridsApi.md#searchrows) | **POST** /v2/agent_grids/{agent_grid_id}/search | Search rows
*AgentTeamProjectsApi* | [**cancelChat**](docs/AgentTeamProjectsApi.md#cancelchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/cancel | Cancel Chat
*AgentTeamProjectsApi* | [**createProject**](docs/AgentTeamProjectsApi.md#createproject) | **POST** /v2/projects/create | Create Project
*AgentTeamProjectsApi* | [**deleteAgentTeamProject**](docs/AgentTeamProjectsApi.md#deleteagentteamproject) | **DELETE** /v2/projects/{project_id} | Delete Agent Team Project
*AgentTeamProjectsApi* | [**generateSuggestions**](docs/AgentTeamProjectsApi.md#generatesuggestions) | **POST** /v2/projects/{project_id}/suggestions/generate | Generate Suggestions
*AgentTeamProjectsApi* | [**generateTitle**](docs/AgentTeamProjectsApi.md#generatetitle) | **POST** /v2/projects/{project_id}/chat/{session_id}/generate-title | Generate Title
*AgentTeamProjectsApi* | [**getProject**](docs/AgentTeamProjectsApi.md#getproject) | **GET** /v2/projects/{project_id} | Get Project
*AgentTeamProjectsApi* | [**getSuggestions**](docs/AgentTeamProjectsApi.md#getsuggestions) | **GET** /v2/projects/{project_id}/suggestions | Get Suggestions
*AgentTeamProjectsApi* | [**hitlRespond**](docs/AgentTeamProjectsApi.md#hitlrespond) | **POST** /v2/projects/{project_id}/chat/{session_id}/hitl-respond | Hitl Respond
*AgentTeamProjectsApi* | [**pollChat**](docs/AgentTeamProjectsApi.md#pollchat) | **POST** /v2/projects/{project_id}/chat/{session_id}/events/{from_timestamp} | Poll Chat
*AgentTeamProjectsApi* | [**pollGenerateAgentConfig**](docs/AgentTeamProjectsApi.md#pollgenerateagentconfig) | **POST** /v2/projects/generate-agent-config/{session_id}/events/{from_timestamp} | Poll Generate Agent Config
*AgentTeamProjectsApi* | [**searchProjects**](docs/AgentTeamProjectsApi.md#searchprojects) | **POST** /v2/projects/ | Search Projects
*AgentTeamProjectsApi* | [**startChat**](docs/AgentTeamProjectsApi.md#startchat) | **POST** /v2/projects/{project_id}/chat | Start Chat
*AgentTeamProjectsApi* | [**startGenerateAgentConfig**](docs/AgentTeamProjectsApi.md#startgenerateagentconfig) | **POST** /v2/projects/generate-agent-config | Start Generate Agent Config
*AgentTeamProjectsApi* | [**testChannelConnection**](docs/AgentTeamProjectsApi.md#testchannelconnection) | **POST** /v2/projects/channels/test | Test Channel Connection
*AgentTeamProjectsApi* | [**updateProject**](docs/AgentTeamProjectsApi.md#updateproject) | **PUT** /v2/projects/{project_id} | Update Project
*AirtableApi* | [**getAirtableBases**](docs/AirtableApi.md#getairtablebases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases
*AirtableApi* | [**getAirtableTables**](docs/AirtableApi.md#getairtabletables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables
*ApiKeysApi* | [**bulkDeleteApiKeys**](docs/ApiKeysApi.md#bulkdeleteapikeys) | **POST** /v2/api_keys/delete | Bulk Delete Api Keys
*ApiKeysApi* | [**bulkUpdateApiKeys**](docs/ApiKeysApi.md#bulkupdateapikeys) | **PUT** /v2/api_keys/update | Bulk Update Api Keys
*ApiKeysApi* | [**createApiKey**](docs/ApiKeysApi.md#createapikey) | **POST** /v2/api_keys/create | Create Api Key
*ApiKeysApi* | [**deleteApiKey**](docs/ApiKeysApi.md#deleteapikey) | **DELETE** /v2/api_keys/{api_key_id} | Delete Api Key
*ApiKeysApi* | [**searchApiKey**](docs/ApiKeysApi.md#searchapikey) | **POST** /v2/api_keys/search | Search Api Key
*ApiKeysApi* | [**updateApiKey**](docs/ApiKeysApi.md#updateapikey) | **PUT** /v2/api_keys/{api_key_id} | Update Api Key
*AsanaApi* | [**getAsanaProjectTasks**](docs/AsanaApi.md#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks
*AsanaApi* | [**getAsanaProjects**](docs/AsanaApi.md#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects
*AsanaApi* | [**getAsanaUsers**](docs/AsanaApi.md#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users
*AsanaApi* | [**getAsanaWorkspaces**](docs/AsanaApi.md#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces
*AtlassianApi* | [**deleteJiraWebhook**](docs/AtlassianApi.md#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
*AtlassianApi* | [**getConfluencePages**](docs/AtlassianApi.md#getconfluencepages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages
*AtlassianApi* | [**getConfluenceSpaces**](docs/AtlassianApi.md#getconfluencespaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces
*AtlassianApi* | [**getJiraAssignees**](docs/AtlassianApi.md#getjiraassignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees
*AtlassianApi* | [**getJiraIssues**](docs/AtlassianApi.md#getjiraissues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues
*AtlassianApi* | [**getJiraProjects**](docs/AtlassianApi.md#getjiraprojects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects
*AtlassianApi* | [**getJiraTransitions**](docs/AtlassianApi.md#getjiratransitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions
*AtlassianApi* | [**listJiraWebhooks**](docs/AtlassianApi.md#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
*ChatbotsApi* | [**bulkDeleteChatbots**](docs/ChatbotsApi.md#bulkdeletechatbots) | **POST** /v2/chatbots/delete | Bulk Delete Chatbots
*ChatbotsApi* | [**bulkUpdateChatbots**](docs/ChatbotsApi.md#bulkupdatechatbots) | **PUT** /v2/chatbots/update | Bulk Update Chatbots
*ChatbotsApi* | [**createChatbot**](docs/ChatbotsApi.md#createchatbot) | **POST** /v2/chatbots/create | Create Chatbot
*ChatbotsApi* | [**deleteChatbot**](docs/ChatbotsApi.md#deletechatbot) | **DELETE** /v2/chatbots/{chatbot_id} | Delete Chatbot
*ChatbotsApi* | [**getChatbot**](docs/ChatbotsApi.md#getchatbot) | **GET** /v2/chatbots/{chatbot_id} | Get Chatbot
*ChatbotsApi* | [**searchChatbots**](docs/ChatbotsApi.md#searchchatbots) | **POST** /v2/chatbots/ | Search Chatbots
*ChatbotsApi* | [**updateChatbot**](docs/ChatbotsApi.md#updatechatbot) | **PUT** /v2/chatbots/{chatbot_id} | Update Chatbot
*ClickUpApi* | [**getClickupSpaces**](docs/ClickUpApi.md#getclickupspaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces
*ClickUpApi* | [**getClickupWorkspaces**](docs/ClickUpApi.md#getclickupworkspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces
*CreditsApi* | [**getCreditBalance**](docs/CreditsApi.md#getcreditbalance) | **GET** /v2/credits/balance | Get Credit Balance
*CreditsApi* | [**getDailyChartData**](docs/CreditsApi.md#getdailychartdata) | **POST** /v2/credits/daily/chart | Get Daily Chart Data
*CreditsApi* | [**getWorkspaceCreditBalance**](docs/CreditsApi.md#getworkspacecreditbalance) | **GET** /v2/credits/workspace_balance | Get Workspace Credit Balance
*CreditsApi* | [**searchCreditTransactions**](docs/CreditsApi.md#searchcredittransactions) | **POST** /v2/credits/search | Search Credit Transactions
*CreditsApi* | [**searchDailyCreditTransactions**](docs/CreditsApi.md#searchdailycredittransactions) | **POST** /v2/credits/search_daily | Search Daily Credit Transactions
*CustomModelsApi* | [**bulkDeleteCustomModels**](docs/CustomModelsApi.md#bulkdeletecustommodels) | **POST** /v2/custom-models/delete | Bulk Delete Custom Models
*CustomModelsApi* | [**createCustomModel**](docs/CustomModelsApi.md#createcustommodel) | **POST** /v2/custom-models/create | Create Custom Model
*CustomModelsApi* | [**deleteCustomModel**](docs/CustomModelsApi.md#deletecustommodel) | **DELETE** /v2/custom-models/{custom_model_id} | Delete Custom Model
*CustomModelsApi* | [**getAvailableModels**](docs/CustomModelsApi.md#getavailablemodels) | **GET** /v2/custom-models/available | Get Available Models
*CustomModelsApi* | [**listOllamaModels**](docs/CustomModelsApi.md#listollamamodels) | **POST** /v2/custom-models/list-ollama-models | List Ollama Models
*CustomModelsApi* | [**searchCustomModels**](docs/CustomModelsApi.md#searchcustommodels) | **POST** /v2/custom-models/search | Search Custom Models
*CustomModelsApi* | [**updateCustomModel**](docs/CustomModelsApi.md#updatecustommodel) | **PUT** /v2/custom-models/{custom_model_id} | Update Custom Model
*DefaultApi* | [**deleteBranding**](docs/DefaultApi.md#deletebranding) | **DELETE** /v2/settings/branding | Delete Branding
*DefaultApi* | [**getBranding**](docs/DefaultApi.md#getbranding) | **GET** /v2/settings/branding | Get Branding
*DefaultApi* | [**getPublicBranding**](docs/DefaultApi.md#getpublicbranding) | **GET** /v2/settings/branding/public | Get Public Branding
*DefaultApi* | [**updateBranding**](docs/DefaultApi.md#updatebranding) | **PUT** /v2/settings/branding | Update Branding
*DocumentsApi* | [**bulkDeleteDocumentCategories**](docs/DocumentsApi.md#bulkdeletedocumentcategories) | **POST** /v2/documents/categories/delete | Bulk Delete Document Categories
*DocumentsApi* | [**bulkDeleteDocuments**](docs/DocumentsApi.md#bulkdeletedocuments) | **POST** /v2/documents/delete | Bulk Delete Documents
*DocumentsApi* | [**bulkDeleteFaqs**](docs/DocumentsApi.md#bulkdeletefaqs) | **POST** /v2/documents/faqs/delete | Bulk Delete Faqs
*DocumentsApi* | [**bulkUpdateDocuments**](docs/DocumentsApi.md#bulkupdatedocuments) | **PUT** /v2/documents/update | Bulk Update Documents
*DocumentsApi* | [**bulkUpdateFaqs**](docs/DocumentsApi.md#bulkupdatefaqs) | **PUT** /v2/documents/faqs/update | Bulk Update Faqs
*DocumentsApi* | [**createDocumentCategory**](docs/DocumentsApi.md#createdocumentcategory) | **POST** /v2/documents/categories/create | Create Document Category
*DocumentsApi* | [**createFaq**](docs/DocumentsApi.md#createfaq) | **POST** /v2/documents/faqs/create | Create Faq
*DocumentsApi* | [**deleteDocument**](docs/DocumentsApi.md#deletedocument) | **DELETE** /v2/documents/{doc_id} | Delete Document
*DocumentsApi* | [**deleteDocumentCategory**](docs/DocumentsApi.md#deletedocumentcategory) | **DELETE** /v2/documents/categories/{cat_id} | Delete Document Category
*DocumentsApi* | [**deleteFaq**](docs/DocumentsApi.md#deletefaq) | **DELETE** /v2/documents/faqs/{faq_id} | Delete Faq
*DocumentsApi* | [**downloadBinaryDocument**](docs/DocumentsApi.md#downloadbinarydocument) | **GET** /v2/documents/download/binary/{doc_id} | Download Binary Document
*DocumentsApi* | [**downloadTextDocument**](docs/DocumentsApi.md#downloadtextdocument) | **GET** /v2/documents/download/text/{doc_id} | Download Text Document
*DocumentsApi* | [**importFaq**](docs/DocumentsApi.md#importfaq) | **POST** /v2/documents/faqs/import | Import Faq
*DocumentsApi* | [**searchDocumentCategories**](docs/DocumentsApi.md#searchdocumentcategories) | **POST** /v2/documents/categories/search | Search Document Categories
*DocumentsApi* | [**searchDocuments**](docs/DocumentsApi.md#searchdocuments) | **POST** /v2/documents/search | Search Documents
*DocumentsApi* | [**searchFaqs**](docs/DocumentsApi.md#searchfaqs) | **POST** /v2/documents/faqs/search | Search Faqs
*DocumentsApi* | [**updateDocument**](docs/DocumentsApi.md#updatedocument) | **PUT** /v2/documents/{doc_id} | Update Document
*DocumentsApi* | [**updateDocumentCategory**](docs/DocumentsApi.md#updatedocumentcategory) | **PUT** /v2/documents/categories/{cat_id} | Update Document Category
*DocumentsApi* | [**updateFaq**](docs/DocumentsApi.md#updatefaq) | **PUT** /v2/documents/faqs/{faq_id} | Update Faq
*DocumentsApi* | [**uploadFromUrlDocument**](docs/DocumentsApi.md#uploadfromurldocument) | **POST** /v2/documents/upload-from-url/{cat_id} | Upload From Url Document
*DocumentsApi* | [**uploadMemoryDocument**](docs/DocumentsApi.md#uploadmemorydocument) | **POST** /v2/documents/upload/{cat_id} | Upload Memory Document
*FineTuningsApi* | [**createImageFt**](docs/FineTuningsApi.md#createimageft) | **POST** /v2/photo_ai/images/ | Create Image Ft
*FineTuningsApi* | [**deleteFileFt**](docs/FineTuningsApi.md#deletefileft) | **DELETE** /v2/photo_ai/files/{file_key} | Delete File Ft
*FineTuningsApi* | [**deleteImageFt**](docs/FineTuningsApi.md#deleteimageft) | **DELETE** /v2/photo_ai/images/{ft_id} | Delete Image Ft
*FineTuningsApi* | [**generateImagePrompt**](docs/FineTuningsApi.md#generateimageprompt) | **POST** /v2/photo_ai/inference/images/generate-prompt | Generate Image Prompt
*FineTuningsApi* | [**generateImages**](docs/FineTuningsApi.md#generateimages) | **POST** /v2/photo_ai/inference/images | Generate Images
*FineTuningsApi* | [**getFileFt**](docs/FineTuningsApi.md#getfileft) | **GET** /v2/photo_ai/files/{file_key} | Get File Ft
*FineTuningsApi* | [**getInferenceResults**](docs/FineTuningsApi.md#getinferenceresults) | **GET** /v2/photo_ai/inference/results/{inference_id} | Get Inference Results
*FineTuningsApi* | [**handleReplicateWebhook**](docs/FineTuningsApi.md#handlereplicatewebhook) | **POST** /v2/photo_ai/webhooks/replicate | Handle Replicate Webhook
*FineTuningsApi* | [**searchImageFts**](docs/FineTuningsApi.md#searchimagefts) | **POST** /v2/photo_ai/images/search | Search Image Fts
*FineTuningsApi* | [**searchInferenceHistory**](docs/FineTuningsApi.md#searchinferencehistory) | **POST** /v2/photo_ai/inference/history | Search Inference History
*FineTuningsApi* | [**updateImageFt**](docs/FineTuningsApi.md#updateimageft) | **PUT** /v2/photo_ai/images/{ft_id} | Update Image Ft
*FineTuningsApi* | [**uploadImageFt**](docs/FineTuningsApi.md#uploadimageft) | **POST** /v2/photo_ai/files/{ft_type}/upload | Upload Image Ft
*FlowAssistantV3Api* | [**createV3FlowAssistantSession**](docs/FlowAssistantV3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*FlowAssistantV3Api* | [**invokeV3FlowAssistantResponse**](docs/FlowAssistantV3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*FlowAssistantV3Api* | [**pollV3FlowAssistantResponse**](docs/FlowAssistantV3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*FlowBatchApi* | [**addRows**](docs/FlowBatchApi.md#addrows) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows | Add Rows
*FlowBatchApi* | [**addRows_0**](docs/FlowBatchApi.md#addrows_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows | Add Rows
*FlowBatchApi* | [**createBatchRun**](docs/FlowBatchApi.md#createbatchrun) | **POST** /v2/flows/{flow_id}/batch | Create Batch Run
*FlowBatchApi* | [**createBatchRun_0**](docs/FlowBatchApi.md#createbatchrun_0) | **POST** /v2/flows/{flow_id}/batch | Create Batch Run
*FlowBatchApi* | [**deleteBatchRun**](docs/FlowBatchApi.md#deletebatchrun) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id} | Delete Batch Run
*FlowBatchApi* | [**deleteBatchRun_0**](docs/FlowBatchApi.md#deletebatchrun_0) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id} | Delete Batch Run
*FlowBatchApi* | [**deleteRow**](docs/FlowBatchApi.md#deleterow) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Delete Row
*FlowBatchApi* | [**deleteRow_0**](docs/FlowBatchApi.md#deleterow_0) | **DELETE** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Delete Row
*FlowBatchApi* | [**executeBatch**](docs/FlowBatchApi.md#executebatch) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute | Execute Batch
*FlowBatchApi* | [**executeBatch_0**](docs/FlowBatchApi.md#executebatch_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute | Execute Batch
*FlowBatchApi* | [**executeFiltered**](docs/FlowBatchApi.md#executefiltered) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute-filtered | Execute Filtered
*FlowBatchApi* | [**executeFiltered_0**](docs/FlowBatchApi.md#executefiltered_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/execute-filtered | Execute Filtered
*FlowBatchApi* | [**executeRow**](docs/FlowBatchApi.md#executerow) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/execute | Execute Row
*FlowBatchApi* | [**executeRow_0**](docs/FlowBatchApi.md#executerow_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/execute | Execute Row
*FlowBatchApi* | [**exportCsv**](docs/FlowBatchApi.md#exportcsv) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Export Csv
*FlowBatchApi* | [**exportCsv_0**](docs/FlowBatchApi.md#exportcsv_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Export Csv
*FlowBatchApi* | [**getBatchRun**](docs/FlowBatchApi.md#getbatchrun) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getBatchRun_0**](docs/FlowBatchApi.md#getbatchrun_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getExportZipStatus**](docs/FlowBatchApi.md#getexportzipstatus) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**getExportZipStatus_0**](docs/FlowBatchApi.md#getexportzipstatus_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**importCsv**](docs/FlowBatchApi.md#importcsv) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**importCsv_0**](docs/FlowBatchApi.md#importcsv_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**listBatchRuns**](docs/FlowBatchApi.md#listbatchruns) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**listBatchRuns_0**](docs/FlowBatchApi.md#listbatchruns_0) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**searchBatchRun**](docs/FlowBatchApi.md#searchbatchrun) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**searchBatchRun_0**](docs/FlowBatchApi.md#searchbatchrun_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**startExportZip**](docs/FlowBatchApi.md#startexportzip) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip | Start Export Zip
*FlowBatchApi* | [**startExportZip_0**](docs/FlowBatchApi.md#startexportzip_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip | Start Export Zip
*FlowBatchApi* | [**stopAllRows**](docs/FlowBatchApi.md#stopallrows) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/stop-all | Stop All Rows
*FlowBatchApi* | [**stopAllRows_0**](docs/FlowBatchApi.md#stopallrows_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/stop-all | Stop All Rows
*FlowBatchApi* | [**stopRow**](docs/FlowBatchApi.md#stoprow) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/stop | Stop Row
*FlowBatchApi* | [**stopRow_0**](docs/FlowBatchApi.md#stoprow_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id}/stop | Stop Row
*FlowBatchApi* | [**updateBatchRun**](docs/FlowBatchApi.md#updatebatchrun) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id} | Update Batch Run
*FlowBatchApi* | [**updateBatchRun_0**](docs/FlowBatchApi.md#updatebatchrun_0) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id} | Update Batch Run
*FlowBatchApi* | [**updateRow**](docs/FlowBatchApi.md#updaterow) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Update Row
*FlowBatchApi* | [**updateRow_0**](docs/FlowBatchApi.md#updaterow_0) | **PUT** /v2/flows/{flow_id}/batch/{batch_run_id}/rows/{row_id} | Update Row
*FlowMessagesApi* | [**searchFlowMessages**](docs/FlowMessagesApi.md#searchflowmessages) | **POST** /v2/chatbots/search/{session_id} | Search Flow Messages
*FlowSessionsApi* | [**deleteChatbotSessionView**](docs/FlowSessionsApi.md#deletechatbotsessionview) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View
*FlowSessionsApi* | [**getChartFeedback**](docs/FlowSessionsApi.md#getchartfeedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback
*FlowSessionsApi* | [**getChartSessionDuration**](docs/FlowSessionsApi.md#getchartsessionduration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration
*FlowSessionsApi* | [**getChatbotSessionView**](docs/FlowSessionsApi.md#getchatbotsessionview) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View
*FlowSessionsApi* | [**getToolCallsChartFeedback**](docs/FlowSessionsApi.md#gettoolcallschartfeedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback
*FlowSessionsApi* | [**searchChatbotSessionsView**](docs/FlowSessionsApi.md#searchchatbotsessionsview) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View
*FlowSessionsApi* | [**searchFlowEvent**](docs/FlowSessionsApi.md#searchflowevent) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event
*FlowSessionsApi* | [**updateChatbotSessionView**](docs/FlowSessionsApi.md#updatechatbotsessionview) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View
*FlowWebhooksApi* | [**executeThirdPartyWebhook**](docs/FlowWebhooksApi.md#executethirdpartywebhook) | **POST** /v2/flows/webhooks/third_party_integrations/{trigger_type} | Execute Third Party Webhook
*FlowWebhooksApi* | [**executeWebhook**](docs/FlowWebhooksApi.md#executewebhook) | **POST** /v2/flows/webhooks/{chatbot_id} | Execute Webhook
*FlowWebhooksApi* | [**executeWebhookFromFlow**](docs/FlowWebhooksApi.md#executewebhookfromflow) | **POST** /v2/flows/webhooks/from_flow/{flow_id} | Execute Webhook From Flow
*FlowWebhooksApi* | [**executeWebhookTriggerGet**](docs/FlowWebhooksApi.md#executewebhooktriggerget) | **GET** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Get
*FlowWebhooksApi* | [**executeWebhookTriggerPost**](docs/FlowWebhooksApi.md#executewebhooktriggerpost) | **POST** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Post
*FlowWebhooksApi* | [**getInstallationMetadata**](docs/FlowWebhooksApi.md#getinstallationmetadata) | **GET** /v2/flows/webhooks/third_party_integrations/installation_metadata | Get Installation Metadata
*FlowsApi* | [**bulkDeleteFlows**](docs/FlowsApi.md#bulkdeleteflows) | **POST** /v2/flows/delete | Bulk Delete Flows
*FlowsApi* | [**bulkUpdateFlows**](docs/FlowsApi.md#bulkupdateflows) | **POST** /v2/flows/update | Bulk Update Flows
*FlowsApi* | [**cancelFlowSession**](docs/FlowsApi.md#cancelflowsession) | **POST** /v2/flows/sessions/{session_id}/cancel | Cancel Flow Session
*FlowsApi* | [**createChatbotSession**](docs/FlowsApi.md#createchatbotsession) | **POST** /v2/flows/sessions/create | Create Chatbot Session
*FlowsApi* | [**createFlow**](docs/FlowsApi.md#createflow) | **POST** /v2/flows/create | Create Flow
*FlowsApi* | [**createFlowCategory**](docs/FlowsApi.md#createflowcategory) | **POST** /v2/flows/categories/create | Create Flow Category
*FlowsApi* | [**createFlowCron**](docs/FlowsApi.md#createflowcron) | **POST** /v2/flows/crons/create | Create Flow Cron
*FlowsApi* | [**createFlowSession**](docs/FlowsApi.md#createflowsession) | **POST** /v2/flows/sessions/from_flow/create | Create Flow Session
*FlowsApi* | [**createMessageFeedback**](docs/FlowsApi.md#createmessagefeedback) | **POST** /v2/flows/sessions/{session_id}/feedback | Create Message Feedback
*FlowsApi* | [**deleteAttachment**](docs/FlowsApi.md#deleteattachment) | **DELETE** /v2/flows/sessions/{session_id}/attachments/{file_id} | Delete Attachment
*FlowsApi* | [**deleteFlow**](docs/FlowsApi.md#deleteflow) | **DELETE** /v2/flows/{flow_id} | Delete Flow
*FlowsApi* | [**deleteFlowCategory**](docs/FlowsApi.md#deleteflowcategory) | **DELETE** /v2/flows/categories/{cat_id} | Delete Flow Category
*FlowsApi* | [**deleteFlowCron**](docs/FlowsApi.md#deleteflowcron) | **DELETE** /v2/flows/crons/{flow_id}/{cron_id} | Delete Flow Cron
*FlowsApi* | [**downloadAttachment**](docs/FlowsApi.md#downloadattachment) | **GET** /v2/flows/sessions/{session_id}/attachments/{file_id} | Download attachment
*FlowsApi* | [**executeFlowCron**](docs/FlowsApi.md#executeflowcron) | **POST** /v2/flows/crons/{flow_id}/{cron_id}/execute | Execute Flow Cron
*FlowsApi* | [**fireChatHook**](docs/FlowsApi.md#firechathook) | **POST** /v2/flows/sessions/{session_id}/hook | Fire Chat Hook
*FlowsApi* | [**generateCommitMessage**](docs/FlowsApi.md#generatecommitmessage) | **POST** /v2/flows/{flow_id}/generate-commit-msg | Generate Commit Message
*FlowsApi* | [**get**](docs/FlowsApi.md#get) | **GET** /v2/flows/{flow_id} | Get
*FlowsApi* | [**getAllComponents**](docs/FlowsApi.md#getallcomponents) | **GET** /v2/flows/components/all | Get All Components
*FlowsApi* | [**getArtefactContent**](docs/FlowsApi.md#getartefactcontent) | **GET** /v2/flows/sessions/{session_id}/artefacts/{artefact_id} | Get artefact content
*FlowsApi* | [**getAttachments**](docs/FlowsApi.md#getattachments) | **GET** /v2/flows/sessions/{session_id}/attachments | Get Attachments
*FlowsApi* | [**getFlowVersions**](docs/FlowsApi.md#getflowversions) | **GET** /v2/flows/{flow_id}/version_history | Get Flow Versions
*FlowsApi* | [**getInvokedFlowResults**](docs/FlowsApi.md#getinvokedflowresults) | **GET** /v2/flows/{flow_id}/{task_id} | Get Invoked Flow Results
*FlowsApi* | [**getPublicFlow**](docs/FlowsApi.md#getpublicflow) | **GET** /v2/flows/public/{flow_id} | Get Public Flow
*FlowsApi* | [**getTriggerTypes**](docs/FlowsApi.md#gettriggertypes) | **POST** /v2/flows/{flow_id}/triggers | Get Trigger Types
*FlowsApi* | [**invokeFlow**](docs/FlowsApi.md#invokeflow) | **POST** /v2/flows/{flow_id}/invoke | Invoke Flow
*FlowsApi* | [**invokeFlowResponse**](docs/FlowsApi.md#invokeflowresponse) | **POST** /v2/flows/sessions/{session_id}/invoke | Invoke Flow Response
*FlowsApi* | [**invokeFlowSingleton**](docs/FlowsApi.md#invokeflowsingleton) | **POST** /v2/flows/{flow_id}/invoke_singleton | Invoke Flow Singleton
*FlowsApi* | [**pollFlowResponse**](docs/FlowsApi.md#pollflowresponse) | **POST** /v2/flows/sessions/{session_id}/invocation_response/{from_timestamp} | Poll Flow Response
*FlowsApi* | [**publishFlow**](docs/FlowsApi.md#publishflow) | **POST** /v2/flows/{flow_id}/publish | Publish Flow
*FlowsApi* | [**restoreFlowVersion**](docs/FlowsApi.md#restoreflowversion) | **POST** /v2/flows/{flow_id}/version_history/{branch}/restore | Restore Flow Version
*FlowsApi* | [**resumeHook**](docs/FlowsApi.md#resumehook) | **POST** /v2/flows/sessions/{session_id}/resume-hook | Resume Hook
*FlowsApi* | [**search**](docs/FlowsApi.md#search) | **POST** /v2/flows/ | Search
*FlowsApi* | [**searchAll**](docs/FlowsApi.md#searchall) | **POST** /v2/flows/all | Search All
*FlowsApi* | [**searchFlowCategories**](docs/FlowsApi.md#searchflowcategories) | **POST** /v2/flows/categories/search | Search Flow Categories
*FlowsApi* | [**searchFlowCrons**](docs/FlowsApi.md#searchflowcrons) | **POST** /v2/flows/crons/search | Search Flow Crons
*FlowsApi* | [**updateFlow**](docs/FlowsApi.md#updateflow) | **PUT** /v2/flows/{flow_id} | Update Flow
*FlowsApi* | [**updateFlowCategory**](docs/FlowsApi.md#updateflowcategory) | **PUT** /v2/flows/categories/{cat_id} | Update Flow Category
*FlowsApi* | [**updateFlowCron**](docs/FlowsApi.md#updateflowcron) | **PUT** /v2/flows/crons/{flow_id}/{cron_id} | Update Flow Cron
*FlowsApi* | [**updateSessionVariables**](docs/FlowsApi.md#updatesessionvariables) | **PATCH** /v2/flows/sessions/{session_id}/variables | Update Session Variables
*FlowsApi* | [**uploadAttachments**](docs/FlowsApi.md#uploadattachments) | **POST** /v2/flows/sessions/{session_id}/attachments | Upload Attachments
*GatewayApi* | [**resolveIntegrationGatewayToken**](docs/GatewayApi.md#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
*GitHubApi* | [**getRepos**](docs/GitHubApi.md#getrepos) | **GET** /v2/integrations/github/repos | Get Repos
*GitLabApi* | [**getBranches**](docs/GitLabApi.md#getbranches) | **GET** /v2/integrations/gitlab/branches | Get Branches
*GitLabApi* | [**getProjects**](docs/GitLabApi.md#getprojects) | **GET** /v2/integrations/gitlab/projects | Get Projects
*GoogleApi* | [**getAllowedDirectories**](docs/GoogleApi.md#getalloweddirectories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories
*GoogleApi* | [**getCalendars**](docs/GoogleApi.md#getcalendars) | **GET** /v2/integrations/google/calendar | Get Calendars
*GoogleApi* | [**getDriveFolders**](docs/GoogleApi.md#getdrivefolders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders
*GoogleApi* | [**getPickerToken**](docs/GoogleApi.md#getpickertoken) | **GET** /v2/integrations/google/picker_token | Get Picker Token
*GoogleApi* | [**getSheets**](docs/GoogleApi.md#getsheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets
*GoogleApi* | [**updateAllowedDirectories**](docs/GoogleApi.md#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories
*GoogleAdsApi* | [**addKeywordToGroup**](docs/GoogleAdsApi.md#addkeywordtogroup) | **POST** /v2/integrations/google_ads/keyword/add_to_group | Add Keyword To Group
*GoogleAdsApi* | [**analyzeNotAssignedKeywords**](docs/GoogleAdsApi.md#analyzenotassignedkeywords) | **POST** /v2/integrations/google_ads/analyze_not_assigned_keywords | Analyze Not Assigned Keywords
*GoogleAdsApi* | [**getGoogleAdsCampaigns**](docs/GoogleAdsApi.md#getgoogleadscampaigns) | **POST** /v2/integrations/google_ads/campaigns | Get Google Ads Campaigns
*GoogleAdsApi* | [**getGoogleAdsCustomers**](docs/GoogleAdsApi.md#getgoogleadscustomers) | **POST** /v2/integrations/google_ads/customers | Get Google Ads Customers
*GoogleAdsApi* | [**getGoogleAdsGroups**](docs/GoogleAdsApi.md#getgoogleadsgroups) | **POST** /v2/integrations/google_ads/groups | Get Google Ads Groups
*GoogleAdsApi* | [**getRecommendations**](docs/GoogleAdsApi.md#getrecommendations) | **POST** /v2/integrations/google_ads/recommendations/ | Get Recommendations
*GoogleAdsApi* | [**importGoogleAdsCampaigns**](docs/GoogleAdsApi.md#importgoogleadscampaigns) | **POST** /v2/integrations/google_ads/campaigns/import | Import Google Ads Campaigns
*GoogleAdsApi* | [**importGoogleAdsCustomers**](docs/GoogleAdsApi.md#importgoogleadscustomers) | **POST** /v2/integrations/google_ads/customers/import | Import Google Ads Customers
*GoogleAdsApi* | [**importGoogleAdsGroups**](docs/GoogleAdsApi.md#importgoogleadsgroups) | **POST** /v2/integrations/google_ads/groups/import | Import Google Ads Groups
*GoogleAdsApi* | [**removeKeywordFromGroup**](docs/GoogleAdsApi.md#removekeywordfromgroup) | **POST** /v2/integrations/google_ads/keyword/remove_from_group | Remove Keyword From Group
*GoogleAdsApi* | [**updateGoogleAdsCampaign**](docs/GoogleAdsApi.md#updategoogleadscampaign) | **PUT** /v2/integrations/google_ads/campaigns/{customer_id}/{campaign_id} | Update Google Ads Campaign
*GoogleAdsApi* | [**updateGoogleAdsCustomerUpdate**](docs/GoogleAdsApi.md#updategoogleadscustomerupdate) | **PUT** /v2/integrations/google_ads/customers/{customer_id} | Update Google Ads Customer Update
*GoogleAdsApi* | [**updateGoogleAdsGroup**](docs/GoogleAdsApi.md#updategoogleadsgroup) | **PUT** /v2/integrations/google_ads/groups/{customer_id}/{campaign_id}/{group_id} | Update Google Ads Group
*HubSpotApi* | [**getActors**](docs/HubSpotApi.md#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
*ImagesApi* | [**convertImage**](docs/ImagesApi.md#convertimage) | **POST** /v2/images/convert | Convert Image
*ImagesApi* | [**getScreenshot**](docs/ImagesApi.md#getscreenshot) | **POST** /v2/images/screenshot | Get Screenshot
*ImagesApi* | [**optimizeImage**](docs/ImagesApi.md#optimizeimage) | **POST** /v2/images/optimize | Optimize Image
*InstagramApi* | [**getProfileInformation**](docs/InstagramApi.md#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
*IntegrationsApi* | [**adminUi**](docs/IntegrationsApi.md#adminui) | **POST** /v2/integrations/zendesk_channel/admin_ui | Admin Ui
*IntegrationsApi* | [**channelback**](docs/IntegrationsApi.md#channelback) | **POST** /v2/integrations/zendesk_channel/channelback | Channelback
*IntegrationsApi* | [**createIntegration**](docs/IntegrationsApi.md#createintegration) | **POST** /v2/integrations/{slug}/integrate | Create Integration
*IntegrationsApi* | [**customerDataRequest**](docs/IntegrationsApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*IntegrationsApi* | [**customerRedact**](docs/IntegrationsApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*IntegrationsApi* | [**deleteIntegration**](docs/IntegrationsApi.md#deleteintegration) | **DELETE** /v2/integrations/{slug}/{integration_id} | Delete Integration
*IntegrationsApi* | [**deleteJiraWebhook**](docs/IntegrationsApi.md#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
*IntegrationsApi* | [**eventsCallback**](docs/IntegrationsApi.md#eventscallback) | **POST** /v2/integrations/zendesk_channel/events | Events Callback
*IntegrationsApi* | [**getActors**](docs/IntegrationsApi.md#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
*IntegrationsApi* | [**getAirtableBases**](docs/IntegrationsApi.md#getairtablebases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases
*IntegrationsApi* | [**getAirtableTables**](docs/IntegrationsApi.md#getairtabletables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables
*IntegrationsApi* | [**getAllIntegrations**](docs/IntegrationsApi.md#getallintegrations) | **GET** /v2/integrations/all | Get All Integrations
*IntegrationsApi* | [**getAllowedDirectories**](docs/IntegrationsApi.md#getalloweddirectories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories
*IntegrationsApi* | [**getAsanaProjectTasks**](docs/IntegrationsApi.md#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks
*IntegrationsApi* | [**getAsanaProjects**](docs/IntegrationsApi.md#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects
*IntegrationsApi* | [**getAsanaUsers**](docs/IntegrationsApi.md#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users
*IntegrationsApi* | [**getAsanaWorkspaces**](docs/IntegrationsApi.md#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces
*IntegrationsApi* | [**getBranches**](docs/IntegrationsApi.md#getbranches) | **GET** /v2/integrations/gitlab/branches | Get Branches
*IntegrationsApi* | [**getCalendars**](docs/IntegrationsApi.md#getcalendars) | **GET** /v2/integrations/google/calendar | Get Calendars
*IntegrationsApi* | [**getClickupSpaces**](docs/IntegrationsApi.md#getclickupspaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces
*IntegrationsApi* | [**getClickupWorkspaces**](docs/IntegrationsApi.md#getclickupworkspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces
*IntegrationsApi* | [**getConfluencePages**](docs/IntegrationsApi.md#getconfluencepages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages
*IntegrationsApi* | [**getConfluenceSpaces**](docs/IntegrationsApi.md#getconfluencespaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces
*IntegrationsApi* | [**getDriveFolders**](docs/IntegrationsApi.md#getdrivefolders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders
*IntegrationsApi* | [**getHubspotCustomChannelConnect**](docs/IntegrationsApi.md#gethubspotcustomchannelconnect) | **GET** /v2/integrations/hubspot_custom_channel_connect | Get Hubspot Custom Channel Connect
*IntegrationsApi* | [**getIntegration**](docs/IntegrationsApi.md#getintegration) | **GET** /v2/integrations/{slug}/{integration_id} | Get Integration
*IntegrationsApi* | [**getJiraAssignees**](docs/IntegrationsApi.md#getjiraassignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees
*IntegrationsApi* | [**getJiraIssues**](docs/IntegrationsApi.md#getjiraissues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues
*IntegrationsApi* | [**getJiraProjects**](docs/IntegrationsApi.md#getjiraprojects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects
*IntegrationsApi* | [**getJiraTransitions**](docs/IntegrationsApi.md#getjiratransitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions
*IntegrationsApi* | [**getMembers**](docs/IntegrationsApi.md#getmembers) | **GET** /v2/integrations/wix/members | Get Members
*IntegrationsApi* | [**getPickerToken**](docs/IntegrationsApi.md#getpickertoken) | **GET** /v2/integrations/google/picker_token | Get Picker Token
*IntegrationsApi* | [**getPowerbiWorkspaces**](docs/IntegrationsApi.md#getpowerbiworkspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces
*IntegrationsApi* | [**getProfileInformation**](docs/IntegrationsApi.md#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
*IntegrationsApi* | [**getProjects**](docs/IntegrationsApi.md#getprojects) | **GET** /v2/integrations/gitlab/projects | Get Projects
*IntegrationsApi* | [**getRepos**](docs/IntegrationsApi.md#getrepos) | **GET** /v2/integrations/github/repos | Get Repos
*IntegrationsApi* | [**getSheets**](docs/IntegrationsApi.md#getsheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets
*IntegrationsApi* | [**getShopify**](docs/IntegrationsApi.md#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify
*IntegrationsApi* | [**getSlackChannels**](docs/IntegrationsApi.md#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
*IntegrationsApi* | [**getSlackWorkspaces**](docs/IntegrationsApi.md#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
*IntegrationsApi* | [**getWordpressPostCategories**](docs/IntegrationsApi.md#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
*IntegrationsApi* | [**getWordpressPostTags**](docs/IntegrationsApi.md#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
*IntegrationsApi* | [**getWordpressSites**](docs/IntegrationsApi.md#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
*IntegrationsApi* | [**integrationCallback**](docs/IntegrationsApi.md#integrationcallback) | **GET** /v2/integrations/{slug}/callback | Integration Callback
*IntegrationsApi* | [**listJiraWebhooks**](docs/IntegrationsApi.md#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
*IntegrationsApi* | [**listZendeskKbCategories**](docs/IntegrationsApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*IntegrationsApi* | [**listZendeskKbLabels**](docs/IntegrationsApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*IntegrationsApi* | [**listZendeskKbSections**](docs/IntegrationsApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*IntegrationsApi* | [**manifest**](docs/IntegrationsApi.md#manifest) | **GET** /v2/integrations/zendesk_channel/manifest.json | Manifest
*IntegrationsApi* | [**messagingWebhook**](docs/IntegrationsApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*IntegrationsApi* | [**messagingWebhookHead**](docs/IntegrationsApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head
*IntegrationsApi* | [**resolveIntegrationGatewayToken**](docs/IntegrationsApi.md#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
*IntegrationsApi* | [**searchIntegrations**](docs/IntegrationsApi.md#searchintegrations) | **POST** /v2/integrations/{slug} | Search Integrations
*IntegrationsApi* | [**shopRedact**](docs/IntegrationsApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*IntegrationsApi* | [**subscriptionCancel**](docs/IntegrationsApi.md#subscriptioncancel) | **POST** /v2/integrations/shopify/webhooks/billing/subscription_cancel | Subscription Cancel
*IntegrationsApi* | [**subscriptionUpdate**](docs/IntegrationsApi.md#subscriptionupdate) | **POST** /v2/integrations/shopify/webhooks/billing/subscription_update | Subscription Update
*IntegrationsApi* | [**updateAdminConsent**](docs/IntegrationsApi.md#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
*IntegrationsApi* | [**updateAllowedDirectories**](docs/IntegrationsApi.md#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories
*LogsApi* | [**searchLogs**](docs/LogsApi.md#searchlogs) | **POST** /v2/logs/search | Search logs
*MCPConnectorsApi* | [**createMcpConnector**](docs/MCPConnectorsApi.md#createmcpconnector) | **POST** /v2/mcp_connectors/create | Create Mcp Connector
*MCPConnectorsApi* | [**deleteMcpConnector**](docs/MCPConnectorsApi.md#deletemcpconnector) | **DELETE** /v2/mcp_connectors/{connector_id} | Delete Mcp Connector
*MCPConnectorsApi* | [**getMcpConnector**](docs/MCPConnectorsApi.md#getmcpconnector) | **GET** /v2/mcp_connectors/{connector_id} | Get Mcp Connector
*MCPConnectorsApi* | [**searchMcpConnectors**](docs/MCPConnectorsApi.md#searchmcpconnectors) | **POST** /v2/mcp_connectors/search | Search Mcp Connectors
*MCPConnectorsApi* | [**testMcpConnector**](docs/MCPConnectorsApi.md#testmcpconnector) | **POST** /v2/mcp_connectors/{connector_id}/test | Test Mcp Connector
*MCPConnectorsApi* | [**updateMcpConnector**](docs/MCPConnectorsApi.md#updatemcpconnector) | **PUT** /v2/mcp_connectors/{connector_id} | Update Mcp Connector
*MCPServersApi* | [**bulkDeleteMcpServers**](docs/MCPServersApi.md#bulkdeletemcpservers) | **POST** /v2/mcp_servers/delete | Bulk Delete Mcp Servers
*MCPServersApi* | [**createMcpServer**](docs/MCPServersApi.md#createmcpserver) | **POST** /v2/mcp_servers/create | Create Mcp Server
*MCPServersApi* | [**deleteMcpServer**](docs/MCPServersApi.md#deletemcpserver) | **DELETE** /v2/mcp_servers/{mcp_server_id} | Delete Mcp Server
*MCPServersApi* | [**getAllMcpSubservers**](docs/MCPServersApi.md#getallmcpsubservers) | **GET** /v2/mcp_servers/all | Get All Mcp Subservers
*MCPServersApi* | [**getMcpServer**](docs/MCPServersApi.md#getmcpserver) | **GET** /v2/mcp_servers/{mcp_server_id} | Get Mcp Server
*MCPServersApi* | [**searchMcpServers**](docs/MCPServersApi.md#searchmcpservers) | **POST** /v2/mcp_servers/ | Search Mcp Servers
*MCPServersApi* | [**updateMcpServer**](docs/MCPServersApi.md#updatemcpserver) | **PUT** /v2/mcp_servers/{mcp_server_id} | Update Mcp Server
*MeApi* | [**completeUserOnboarding**](docs/MeApi.md#completeuseronboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding
*MeApi* | [**getUserOnboarding**](docs/MeApi.md#getuseronboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding
*MediaApi* | [**getTranscript**](docs/MediaApi.md#gettranscript) | **POST** /v2/media/transcript | Get Transcript
*MediaApi* | [**getTranscriptResult**](docs/MediaApi.md#gettranscriptresult) | **POST** /v2/media/transcript_status | Get Transcript Result
*MediaApi* | [**getYoutubeTranscript**](docs/MediaApi.md#getyoutubetranscript) | **POST** /v2/media/youtube/transcript | Get Youtube Transcript
*MemoryApi* | [**createNode**](docs/MemoryApi.md#createnode) | **POST** /v2/memory/node/create | Create Node
*MemoryApi* | [**deleteNode**](docs/MemoryApi.md#deletenode) | **DELETE** /v2/memory/node/{node_id} | Delete Node
*MemoryApi* | [**getNode**](docs/MemoryApi.md#getnode) | **POST** /v2/memory/node/{node_id} | Get Node
*MemoryApi* | [**getOffloadedContent**](docs/MemoryApi.md#getoffloadedcontent) | **POST** /v2/memory/node/{node_id}/offload/{offload_id} | Get Offloaded Content
*MemoryApi* | [**processDocuments**](docs/MemoryApi.md#processdocuments) | **POST** /v2/memory/process-documents | Process Documents
*MemoryApi* | [**searchMemoryCategories**](docs/MemoryApi.md#searchmemorycategories) | **POST** /v2/memory/search | Search Memory Categories
*MemoryApi* | [**searchMemoryNodeName**](docs/MemoryApi.md#searchmemorynodename) | **POST** /v2/memory/search_node_name | Search Memory Node Name
*MemoryApi* | [**searchMemoryNodePath**](docs/MemoryApi.md#searchmemorynodepath) | **POST** /v2/memory/search_node_path | Search Memory Node Path
*MemoryApi* | [**updateNode**](docs/MemoryApi.md#updatenode) | **PUT** /v2/memory/node/{node_id} | Update Node
*MemoryApi* | [**uploadMemoryNodeDocument**](docs/MemoryApi.md#uploadmemorynodedocument) | **POST** /v2/memory/upload/{cat_id} | Upload Memory Node Document
*MicrosoftOutlookApi* | [**updateAdminConsent**](docs/MicrosoftOutlookApi.md#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
*ObservabilityDriverApi* | [**activateLangfuseObservabilityDriver**](docs/ObservabilityDriverApi.md#activatelangfuseobservabilitydriver) | **POST** /v2/observability_driver/langfuse | Activate Langfuse Observability Driver
*ObservabilityDriverApi* | [**deleteObservabilityDriver**](docs/ObservabilityDriverApi.md#deleteobservabilitydriver) | **DELETE** /v2/observability_driver/{driver_type} | Delete Observability Driver
*ObservabilityDriverApi* | [**getObservabilityDriver**](docs/ObservabilityDriverApi.md#getobservabilitydriver) | **GET** /v2/observability_driver/{driver_type} | Get Observability Driver
*ObservabilityDriverApi* | [**getObservabilityDriverWorkspace**](docs/ObservabilityDriverApi.md#getobservabilitydriverworkspace) | **POST** /v2/observability_driver/ | Get Observability Driver Workspace
*ObservabilityDriverApi* | [**updateLangfuseObservabilityDriver**](docs/ObservabilityDriverApi.md#updatelangfuseobservabilitydriver) | **PUT** /v2/observability_driver/langfuse | Update Langfuse Observability Driver
*PhotoAIApi* | [**explore**](docs/PhotoAIApi.md#explore) | **GET** /v2/photo_ai/public/explore | Explore
*PhotoAIApi* | [**getEffects**](docs/PhotoAIApi.md#geteffects) | **GET** /v2/photo_ai/public/effects | Get Effects
*PhotoAIApi* | [**getModels**](docs/PhotoAIApi.md#getmodels) | **GET** /v2/photo_ai/public/models | Get Models
*PhotoAIApi* | [**getStyles**](docs/PhotoAIApi.md#getstyles) | **GET** /v2/photo_ai/public/styles | Get Styles
*PhotoAIApi* | [**getTemplates**](docs/PhotoAIApi.md#gettemplates) | **GET** /v2/photo_ai/public/templates | Get Templates
*PowerBIApi* | [**getPowerbiWorkspaces**](docs/PowerBIApi.md#getpowerbiworkspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces
*ProjectInboxApi* | [**archive**](docs/ProjectInboxApi.md#archive) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/archive | Archive
*ProjectInboxApi* | [**deleteEntry**](docs/ProjectInboxApi.md#deleteentry) | **DELETE** /v2/projects/{project_id}/inbox/{entry_id} | Delete Entry
*ProjectInboxApi* | [**getEntry**](docs/ProjectInboxApi.md#getentry) | **GET** /v2/projects/{project_id}/inbox/{entry_id} | Get Entry
*ProjectInboxApi* | [**markAllRead**](docs/ProjectInboxApi.md#markallread) | **POST** /v2/projects/{project_id}/inbox/mark-all-read | Mark All Read
*ProjectInboxApi* | [**markRead**](docs/ProjectInboxApi.md#markread) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/read | Mark Read
*ProjectInboxApi* | [**searchProjectInbox**](docs/ProjectInboxApi.md#searchprojectinbox) | **POST** /v2/projects/{project_id}/inbox/ | Search Project Inbox
*ProjectInboxApi* | [**unreadCount**](docs/ProjectInboxApi.md#unreadcount) | **GET** /v2/projects/{project_id}/inbox/unread-count | Unread Count
*ProjectIssueTagsApi* | [**createProjectIssueTag**](docs/ProjectIssueTagsApi.md#createprojectissuetag) | **POST** /v2/projects/{project_id}/tags/create | Create Project Issue Tag
*ProjectIssueTagsApi* | [**deleteProjectIssueTag**](docs/ProjectIssueTagsApi.md#deleteprojectissuetag) | **DELETE** /v2/projects/{project_id}/tags/{tag_id} | Delete Project Issue Tag
*ProjectIssueTagsApi* | [**getProjectIssueTag**](docs/ProjectIssueTagsApi.md#getprojectissuetag) | **GET** /v2/projects/{project_id}/tags/{tag_id} | Get Project Issue Tag
*ProjectIssueTagsApi* | [**searchProjectIssueTags**](docs/ProjectIssueTagsApi.md#searchprojectissuetags) | **POST** /v2/projects/{project_id}/tags/ | Search Project Issue Tags
*ProjectIssueTagsApi* | [**updateProjectIssueTag**](docs/ProjectIssueTagsApi.md#updateprojectissuetag) | **PUT** /v2/projects/{project_id}/tags/{tag_id} | Update Project Issue Tag
*ProjectIssuesApi* | [**addUserComment**](docs/ProjectIssuesApi.md#addusercomment) | **POST** /v2/projects/{project_id}/issues/{issue_id}/comments | Add User Comment
*ProjectIssuesApi* | [**cancelAllIssues**](docs/ProjectIssuesApi.md#cancelallissues) | **POST** /v2/projects/{project_id}/issues/cancel-all | Cancel All Issues
*ProjectIssuesApi* | [**cancelIssue**](docs/ProjectIssuesApi.md#cancelissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/cancel | Cancel Issue
*ProjectIssuesApi* | [**createProjectIssue**](docs/ProjectIssuesApi.md#createprojectissue) | **POST** /v2/projects/{project_id}/issues/create | Create Project Issue
*ProjectIssuesApi* | [**deleteIssue**](docs/ProjectIssuesApi.md#deleteissue) | **DELETE** /v2/projects/{project_id}/issues/{issue_id} | Delete Issue
*ProjectIssuesApi* | [**getProjectIssue**](docs/ProjectIssuesApi.md#getprojectissue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue
*ProjectIssuesApi* | [**searchProjectIssues**](docs/ProjectIssuesApi.md#searchprojectissues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues
*ProjectIssuesApi* | [**updateProjectIssue**](docs/ProjectIssuesApi.md#updateprojectissue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue
*PromptsApi* | [**createPrompt**](docs/PromptsApi.md#createprompt) | **POST** /v2/prompts/create | Create Prompt
*PromptsApi* | [**createPromptCategory**](docs/PromptsApi.md#createpromptcategory) | **POST** /v2/prompts/categories/create | Create Prompt Category
*PromptsApi* | [**deletePrompt**](docs/PromptsApi.md#deleteprompt) | **DELETE** /v2/prompts/{prompt_id} | Delete Prompt
*PromptsApi* | [**deletePromptCategory**](docs/PromptsApi.md#deletepromptcategory) | **DELETE** /v2/prompts/categories/{cat_id} | Delete Prompt Category
*PromptsApi* | [**optimizePrompt**](docs/PromptsApi.md#optimizeprompt) | **POST** /v2/prompts/optimize | Optimize Prompt
*PromptsApi* | [**searchPromptCategories**](docs/PromptsApi.md#searchpromptcategories) | **POST** /v2/prompts/categories/search | Search Prompt Categories
*PromptsApi* | [**searchPrompts**](docs/PromptsApi.md#searchprompts) | **POST** /v2/prompts/search | Search Prompts
*PromptsApi* | [**updatePrompt**](docs/PromptsApi.md#updateprompt) | **PUT** /v2/prompts/{prompt_id} | Update Prompt
*PromptsApi* | [**updatePromptCategory**](docs/PromptsApi.md#updatepromptcategory) | **PUT** /v2/prompts/categories/{cat_id} | Update Prompt Category
*SERPApi* | [**searchClusterQuery**](docs/SERPApi.md#searchclusterquery) | **POST** /v2/serp/clusters/keywords | Search Cluster Query
*SERPApi* | [**serpClusterAddQueries**](docs/SERPApi.md#serpclusteraddqueries) | **POST** /v2/serp/clusters/{customer_id}/{campaign_id}/{group_id}/add_keywords | Serp Cluster Add Queries
*SERPApi* | [**serpClusterDeleteCampaign**](docs/SERPApi.md#serpclusterdeletecampaign) | **DELETE** /v2/serp/clusters/{customer_id}/{campaign_id} | Serp Cluster Delete Campaign
*SERPApi* | [**serpClusterDeleteCustomer**](docs/SERPApi.md#serpclusterdeletecustomer) | **DELETE** /v2/serp/clusters/{customer_id} | Serp Cluster Delete Customer
*SERPApi* | [**serpClusterDeleteGroup**](docs/SERPApi.md#serpclusterdeletegroup) | **DELETE** /v2/serp/clusters/{customer_id}/{campaign_id}/{group_id} | Serp Cluster Delete Group
*SERPApi* | [**serpClusterDeleteGroupQueries**](docs/SERPApi.md#serpclusterdeletegroupqueries) | **DELETE** /v2/serp/clusters/{customer_id}/{campaign_id}/{group_id}/delete_queries | Serp Cluster Delete Group Queries
*SERPApi* | [**serpClusterGetGraphNodes**](docs/SERPApi.md#serpclustergetgraphnodes) | **POST** /v2/serp/clusters/graph_nodes | Serp Cluster Get Graph Nodes
*SERPApi* | [**serpClusterGetMatchingGroupsToQuery**](docs/SERPApi.md#serpclustergetmatchinggroupstoquery) | **POST** /v2/serp/clusters/recommended_groups | Serp Cluster Get Matching Groups To Query
*SERPApi* | [**serpClusterGetRelatedKeywordsToQuery**](docs/SERPApi.md#serpclustergetrelatedkeywordstoquery) | **POST** /v2/serp/clusters/related_keywords | Serp Cluster Get Related Keywords To Query
*SERPApi* | [**serpClusterSplitToSubClusters**](docs/SERPApi.md#serpclustersplittosubclusters) | **POST** /v2/serp/clusters/split_sub_clusters | Serp Cluster Split To Sub Clusters
*SERPApi* | [**serpSearch**](docs/SERPApi.md#serpsearch) | **POST** /v2/serp/serp/search | Serp Search
*SERPApi* | [**serpVolumes**](docs/SERPApi.md#serpvolumes) | **POST** /v2/serp/serp/volumes | Serp Volumes
*SERPApi* | [**serpVolumesPingback**](docs/SERPApi.md#serpvolumespingback) | **GET** /v2/serp/serp/volumes/pingback/{id}/{tag} | Serp Volumes Pingback
*SchedulesApi* | [**bulkDeleteSchedules**](docs/SchedulesApi.md#bulkdeleteschedules) | **POST** /v2/schedules/delete | Bulk Delete Schedules
*SchedulesApi* | [**bulkRunSchedules**](docs/SchedulesApi.md#bulkrunschedules) | **POST** /v2/schedules/run | Bulk Run Schedules
*SchedulesApi* | [**bulkUpdateSchedules**](docs/SchedulesApi.md#bulkupdateschedules) | **PUT** /v2/schedules/update | Bulk Update Schedules
*SchedulesApi* | [**createSchedules**](docs/SchedulesApi.md#createschedules) | **POST** /v2/schedules/create | Create Schedules
*SchedulesApi* | [**deleteSchedule**](docs/SchedulesApi.md#deleteschedule) | **DELETE** /v2/schedules/{schedule_id} | Delete Schedule
*SchedulesApi* | [**deleteScheduleUrl**](docs/SchedulesApi.md#deletescheduleurl) | **DELETE** /v2/schedules/{schedule_id}/urls/{domain_id}/{url_id} | Delete Schedule Url
*SchedulesApi* | [**getSchedule**](docs/SchedulesApi.md#getschedule) | **GET** /v2/schedules/{schedule_id} | Get Schedule
*SchedulesApi* | [**getScheduleUrlDetails**](docs/SchedulesApi.md#getscheduleurldetails) | **GET** /v2/schedules/{schedule_id}/urls/{domain_id}/{url_id} | Get Schedule Url Details
*SchedulesApi* | [**getSchedules**](docs/SchedulesApi.md#getschedules) | **POST** /v2/schedules/ | Get Schedules
*SchedulesApi* | [**runSchedule**](docs/SchedulesApi.md#runschedule) | **POST** /v2/schedules/run/{schedule_id} | Run Schedule
*SchedulesApi* | [**searchScheduleUrls**](docs/SchedulesApi.md#searchscheduleurls) | **POST** /v2/schedules/urls/ | Search Schedule Urls
*SchedulesApi* | [**updateSchedule**](docs/SchedulesApi.md#updateschedule) | **PUT** /v2/schedules/{schedule_id} | Update Schedule
*SemanticSearchApi* | [**getSimilarDocsByDocId**](docs/SemanticSearchApi.md#getsimilardocsbydocid) | **POST** /v2/similarities/document/live | Get Similar Docs By Doc Id
*SemanticSearchApi* | [**getSimilarDocsByQuery**](docs/SemanticSearchApi.md#getsimilardocsbyquery) | **POST** /v2/similarities/query/live | Get Similar Docs By Query
*SemanticSearchApi* | [**scheduleSimilarDocsByDocId**](docs/SemanticSearchApi.md#schedulesimilardocsbydocid) | **POST** /v2/similarities/document | Schedule Similar Docs By Doc Id
*SemanticSearchApi* | [**scheduleSimilarDocsByQuery**](docs/SemanticSearchApi.md#schedulesimilardocsbyquery) | **POST** /v2/similarities/query | Schedule Similar Docs By Query
*ShopifyApi* | [**customerDataRequest**](docs/ShopifyApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*ShopifyApi* | [**customerRedact**](docs/ShopifyApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*ShopifyApi* | [**getShopify**](docs/ShopifyApi.md#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify
*ShopifyApi* | [**shopRedact**](docs/ShopifyApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*ShopifyApi* | [**subscriptionCancel**](docs/ShopifyApi.md#subscriptioncancel) | **POST** /v2/integrations/shopify/webhooks/billing/subscription_cancel | Subscription Cancel
*ShopifyApi* | [**subscriptionUpdate**](docs/ShopifyApi.md#subscriptionupdate) | **POST** /v2/integrations/shopify/webhooks/billing/subscription_update | Subscription Update
*SlackApi* | [**getSlackChannels**](docs/SlackApi.md#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
*SlackApi* | [**getSlackWorkspaces**](docs/SlackApi.md#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
*TagsApi* | [**createTag**](docs/TagsApi.md#createtag) | **POST** /v2/tags/create | Create Tag
*TagsApi* | [**deleteTag**](docs/TagsApi.md#deletetag) | **DELETE** /v2/tags/{tag_id} | Delete Tag
*TagsApi* | [**searchTags**](docs/TagsApi.md#searchtags) | **POST** /v2/tags/search | Search Tags
*TagsApi* | [**updateTag**](docs/TagsApi.md#updatetag) | **PUT** /v2/tags/{tag_id} | Update Tag
*TrackingApi* | [**searchEvents**](docs/TrackingApi.md#searchevents) | **POST** /v2/tracking/events | Search Events
*TrackingApi* | [**searchLinks**](docs/TrackingApi.md#searchlinks) | **POST** /v2/tracking/links | Search Links
*TrackingApi* | [**searchSources**](docs/TrackingApi.md#searchsources) | **POST** /v2/tracking/sources | Search Sources
*TrackingApi* | [**trackClick**](docs/TrackingApi.md#trackclick) | **POST** /v2/tracking/clk | Track Click
*TrackingApi* | [**trackEvent**](docs/TrackingApi.md#trackevent) | **POST** /v2/tracking/evnt | Track Event
*TrackingApi* | [**trackLink**](docs/TrackingApi.md#tracklink) | **POST** /v2/tracking/lnk | Track Link
*V3Api* | [**checkMigrationReadiness**](docs/V3Api.md#checkmigrationreadiness) | **GET** /v3/flows/{flow_id}/migration-readiness | Check Migration Readiness
*V3Api* | [**createV3FlowAssistantSession**](docs/V3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*V3Api* | [**fireSessionClosed**](docs/V3Api.md#firesessionclosed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed
*V3Api* | [**getAllComponentsV3**](docs/V3Api.md#getallcomponentsv3) | **GET** /v3/flows/components/all | Get All Components V3
*V3Api* | [**getTool**](docs/V3Api.md#gettool) | **GET** /v3/tools/{step_name} | Get Tool
*V3Api* | [**getV3Components**](docs/V3Api.md#getv3components) | **GET** /v3/flows/components/v3 | Get V3 Components
*V3Api* | [**invokeV3FlowAssistantResponse**](docs/V3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*V3Api* | [**listTools**](docs/V3Api.md#listtools) | **GET** /v3/tools | List Tools
*V3Api* | [**migrateFlowToV3**](docs/V3Api.md#migrateflowtov3) | **POST** /v3/flows/{flow_id}/migrate-to-v3 | Migrate Flow To V3
*V3Api* | [**pollV3FlowAssistantResponse**](docs/V3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*V3Api* | [**validateComponent**](docs/V3Api.md#validatecomponent) | **POST** /v3/flows/components/{component_id}/validate | Validate Component
*V3Api* | [**validateFlow**](docs/V3Api.md#validateflow) | **POST** /v3/flows/validate | Validate Flow
*WebAuthApi* | [**getUser**](docs/WebAuthApi.md#getuser) | **GET** /v2/auth/me | Get User
*WixApi* | [**getMembers**](docs/WixApi.md#getmembers) | **GET** /v2/integrations/wix/members | Get Members
*WordPressApi* | [**getWordpressPostCategories**](docs/WordPressApi.md#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
*WordPressApi* | [**getWordpressPostTags**](docs/WordPressApi.md#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
*WordPressApi* | [**getWordpressSites**](docs/WordPressApi.md#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
*WorkspacesApi* | [**addWorkspaceUser**](docs/WorkspacesApi.md#addworkspaceuser) | **POST** /v2/workspaces/{workspace_id}/add-member | Add Workspace User
*WorkspacesApi* | [**createWorkspace**](docs/WorkspacesApi.md#createworkspace) | **POST** /v2/workspaces/create | Create Workspace
*WorkspacesApi* | [**deleteWorkspace**](docs/WorkspacesApi.md#deleteworkspace) | **DELETE** /v2/workspaces/{workspace_id} | Delete Workspace
*WorkspacesApi* | [**deleteWorkspaceUser**](docs/WorkspacesApi.md#deleteworkspaceuser) | **DELETE** /v2/workspaces/{workspace_id}/{user_id} | Delete Workspace User
*WorkspacesApi* | [**getWorkspace**](docs/WorkspacesApi.md#getworkspace) | **POST** /v2/workspaces/{workspace_id} | Get Workspace
*WorkspacesApi* | [**searchMyWorkspaces**](docs/WorkspacesApi.md#searchmyworkspaces) | **POST** /v2/workspaces/me/my_workspaces | Search My Workspaces
*WorkspacesApi* | [**searchWorkspaceUsers**](docs/WorkspacesApi.md#searchworkspaceusers) | **POST** /v2/workspaces/{workspace_id}/users | Search Workspace Users
*WorkspacesApi* | [**transferWorkspaceOwnership**](docs/WorkspacesApi.md#transferworkspaceownership) | **POST** /v2/workspaces/{workspace_id}/transfer-ownership/{new_owner_user_id} | Transfer Workspace Ownership
*WorkspacesApi* | [**updateWorkspace**](docs/WorkspacesApi.md#updateworkspace) | **PUT** /v2/workspaces/{workspace_id} | Update Workspace
*WorkspacesApi* | [**updateWorkspaceAutoRecharge**](docs/WorkspacesApi.md#updateworkspaceautorecharge) | **PUT** /v2/workspaces/{workspace_id}/auto-recharge | Update Workspace Auto Recharge
*WorkspacesApi* | [**updateWorkspaceCreditAlertThreshold**](docs/WorkspacesApi.md#updateworkspacecreditalertthreshold) | **PUT** /v2/workspaces/{workspace_id}/credit-alert-threshold | Update Workspace Credit Alert Threshold
*WorkspacesApi* | [**updateWorkspaceCreditLimit**](docs/WorkspacesApi.md#updateworkspacecreditlimit) | **PUT** /v2/workspaces/{workspace_id}/credit-limit | Update Workspace Credit Limit
*WorkspacesApi* | [**updateWorkspaceUser**](docs/WorkspacesApi.md#updateworkspaceuser) | **PUT** /v2/workspaces/{workspace_id}/{user_id} | Update Workspace User
*ZendeskApi* | [**listZendeskKbCategories**](docs/ZendeskApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*ZendeskApi* | [**listZendeskKbLabels**](docs/ZendeskApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*ZendeskApi* | [**listZendeskKbSections**](docs/ZendeskApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*ZendeskChannelApi* | [**adminUi**](docs/ZendeskChannelApi.md#adminui) | **POST** /v2/integrations/zendesk_channel/admin_ui | Admin Ui
*ZendeskChannelApi* | [**channelback**](docs/ZendeskChannelApi.md#channelback) | **POST** /v2/integrations/zendesk_channel/channelback | Channelback
*ZendeskChannelApi* | [**eventsCallback**](docs/ZendeskChannelApi.md#eventscallback) | **POST** /v2/integrations/zendesk_channel/events | Events Callback
*ZendeskChannelApi* | [**manifest**](docs/ZendeskChannelApi.md#manifest) | **GET** /v2/integrations/zendesk_channel/manifest.json | Manifest
*ZendeskChannelApi* | [**messagingWebhook**](docs/ZendeskChannelApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*ZendeskChannelApi* | [**messagingWebhookHead**](docs/ZendeskChannelApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head


### Documentation For Models

 - [AIProjectTemplateCardResponse](docs/AIProjectTemplateCardResponse.md)
 - [AIProjectTemplateDetailResponse](docs/AIProjectTemplateDetailResponse.md)
 - [AIStudioFlowTemplateResponse](docs/AIStudioFlowTemplateResponse.md)
 - [AgentGridBulkInsertResponse](docs/AgentGridBulkInsertResponse.md)
 - [AgentGridCreateRequest](docs/AgentGridCreateRequest.md)
 - [AgentGridFieldRequest](docs/AgentGridFieldRequest.md)
 - [AgentGridFieldResponse](docs/AgentGridFieldResponse.md)
 - [AgentGridFieldType](docs/AgentGridFieldType.md)
 - [AgentGridImportError](docs/AgentGridImportError.md)
 - [AgentGridImportStartResponse](docs/AgentGridImportStartResponse.md)
 - [AgentGridImportStatusResponse](docs/AgentGridImportStatusResponse.md)
 - [AgentGridPreviewResponse](docs/AgentGridPreviewResponse.md)
 - [AgentGridResponse](docs/AgentGridResponse.md)
 - [AgentGridRowInsertRequest](docs/AgentGridRowInsertRequest.md)
 - [AgentGridRowInsertResponse](docs/AgentGridRowInsertResponse.md)
 - [AgentGridRowsBulkInsertRequest](docs/AgentGridRowsBulkInsertRequest.md)
 - [AgentGridSearchListRequest](docs/AgentGridSearchListRequest.md)
 - [AgentGridSearchRequest](docs/AgentGridSearchRequest.md)
 - [AgentGridSearchRequestFiltersValue](docs/AgentGridSearchRequestFiltersValue.md)
 - [AgentGridSearchResponse](docs/AgentGridSearchResponse.md)
 - [AgentTeamProjectChatRequest](docs/AgentTeamProjectChatRequest.md)
 - [AgentTeamProjectCreate](docs/AgentTeamProjectCreate.md)
 - [AgentTeamProjectResponse](docs/AgentTeamProjectResponse.md)
 - [AgentTeamProjectSearchRequest](docs/AgentTeamProjectSearchRequest.md)
 - [AgentTeamProjectUpdate](docs/AgentTeamProjectUpdate.md)
 - [AirtableBaseResponse](docs/AirtableBaseResponse.md)
 - [AirtableBasesResponse](docs/AirtableBasesResponse.md)
 - [AirtableFieldResponse](docs/AirtableFieldResponse.md)
 - [AirtableTableResponse](docs/AirtableTableResponse.md)
 - [AirtableTablesResponse](docs/AirtableTablesResponse.md)
 - [AirtableViewResponse](docs/AirtableViewResponse.md)
 - [AllFlowsSearchRequest](docs/AllFlowsSearchRequest.md)
 - [ApiKeyBulkDeleteRequest](docs/ApiKeyBulkDeleteRequest.md)
 - [ApiKeyBulkUpdateItem](docs/ApiKeyBulkUpdateItem.md)
 - [ApiKeyBulkUpdateRequest](docs/ApiKeyBulkUpdateRequest.md)
 - [ApiKeyCreateRequest](docs/ApiKeyCreateRequest.md)
 - [ApiKeyResponse](docs/ApiKeyResponse.md)
 - [ApiKeySearchRequest](docs/ApiKeySearchRequest.md)
 - [ApiKeyUpdateRequest](docs/ApiKeyUpdateRequest.md)
 - [AppUrlInput](docs/AppUrlInput.md)
 - [AppUrlOutput](docs/AppUrlOutput.md)
 - [AsanaProjectResponse](docs/AsanaProjectResponse.md)
 - [AsanaTaskResponse](docs/AsanaTaskResponse.md)
 - [AsanaUserResponse](docs/AsanaUserResponse.md)
 - [AsanaWorkspaceResponse](docs/AsanaWorkspaceResponse.md)
 - [AspecRatio](docs/AspecRatio.md)
 - [AvailableModelsResponse](docs/AvailableModelsResponse.md)
 - [AvatarChip](docs/AvatarChip.md)
 - [BaseFoundationModel](docs/BaseFoundationModel.md)
 - [BillingProvider](docs/BillingProvider.md)
 - [BoolChar](docs/BoolChar.md)
 - [BrandingResponse](docs/BrandingResponse.md)
 - [BrandingUpdateRequest](docs/BrandingUpdateRequest.md)
 - [CategoryType](docs/CategoryType.md)
 - [ChannelTestRequest](docs/ChannelTestRequest.md)
 - [ChannelTestResponse](docs/ChannelTestResponse.md)
 - [ChartSessionDurationResponse](docs/ChartSessionDurationResponse.md)
 - [ChartsFeedbackRequest](docs/ChartsFeedbackRequest.md)
 - [ChatStartResponse](docs/ChatStartResponse.md)
 - [ChatbotBulkDeleteRequest](docs/ChatbotBulkDeleteRequest.md)
 - [ChatbotBulkUpdateItem](docs/ChatbotBulkUpdateItem.md)
 - [ChatbotBulkUpdateRequest](docs/ChatbotBulkUpdateRequest.md)
 - [ChatbotCreateRequest](docs/ChatbotCreateRequest.md)
 - [ChatbotResponse](docs/ChatbotResponse.md)
 - [ChatbotSearchRequest](docs/ChatbotSearchRequest.md)
 - [ChatbotStatus](docs/ChatbotStatus.md)
 - [ChatbotUpdateRequest](docs/ChatbotUpdateRequest.md)
 - [ClickUpSpaceResponse](docs/ClickUpSpaceResponse.md)
 - [ClickUpWorkspaceResponse](docs/ClickUpWorkspaceResponse.md)
 - [CommunityImageGenerationsResponse](docs/CommunityImageGenerationsResponse.md)
 - [CompleteOnboardingRequest](docs/CompleteOnboardingRequest.md)
 - [Completed](docs/Completed.md)
 - [ComponentValidateRequest](docs/ComponentValidateRequest.md)
 - [ComponentValidationError](docs/ComponentValidationError.md)
 - [ComponentValidationResponse](docs/ComponentValidationResponse.md)
 - [ConfluencePageResponse](docs/ConfluencePageResponse.md)
 - [ConfluencePagesResponse](docs/ConfluencePagesResponse.md)
 - [ConfluenceSpaceResponse](docs/ConfluenceSpaceResponse.md)
 - [ConfluenceSpacesResponse](docs/ConfluenceSpacesResponse.md)
 - [CreditBalanceResponse](docs/CreditBalanceResponse.md)
 - [CreditDailyChartDataRow](docs/CreditDailyChartDataRow.md)
 - [CreditDailyChartRequest](docs/CreditDailyChartRequest.md)
 - [CreditDailyChartResponse](docs/CreditDailyChartResponse.md)
 - [CreditDailyTransactionResponse](docs/CreditDailyTransactionResponse.md)
 - [CreditDailyTransactionSearchRequest](docs/CreditDailyTransactionSearchRequest.md)
 - [CreditTransactionResponse](docs/CreditTransactionResponse.md)
 - [CreditTransactionSearchRequest](docs/CreditTransactionSearchRequest.md)
 - [CustomModelBulkDeleteRequest](docs/CustomModelBulkDeleteRequest.md)
 - [CustomModelCompatibility](docs/CustomModelCompatibility.md)
 - [CustomModelCreateRequest](docs/CustomModelCreateRequest.md)
 - [CustomModelFamily](docs/CustomModelFamily.md)
 - [CustomModelProvider](docs/CustomModelProvider.md)
 - [CustomModelResponse](docs/CustomModelResponse.md)
 - [CustomModelSearchRequest](docs/CustomModelSearchRequest.md)
 - [CustomModelUpdateRequest](docs/CustomModelUpdateRequest.md)
 - [CustomerDataRequestPayload](docs/CustomerDataRequestPayload.md)
 - [CustomerRedactPayload](docs/CustomerRedactPayload.md)
 - [Data](docs/Data.md)
 - [DeleteNodeRequest](docs/DeleteNodeRequest.md)
 - [DocumentBulkDeleteRequest](docs/DocumentBulkDeleteRequest.md)
 - [DocumentBulkUpdateItem](docs/DocumentBulkUpdateItem.md)
 - [DocumentBulkUpdateRequest](docs/DocumentBulkUpdateRequest.md)
 - [DocumentCategoryBulkDeleteRequest](docs/DocumentCategoryBulkDeleteRequest.md)
 - [DocumentCategoryCreateRequest](docs/DocumentCategoryCreateRequest.md)
 - [DocumentCategoryResponse](docs/DocumentCategoryResponse.md)
 - [DocumentCategorySearchRequest](docs/DocumentCategorySearchRequest.md)
 - [DocumentCategoryUpdateRequest](docs/DocumentCategoryUpdateRequest.md)
 - [DocumentContent](docs/DocumentContent.md)
 - [DocumentContentResponse](docs/DocumentContentResponse.md)
 - [DocumentResponse](docs/DocumentResponse.md)
 - [DocumentSearchRequest](docs/DocumentSearchRequest.md)
 - [DocumentSimilarityRequest](docs/DocumentSimilarityRequest.md)
 - [DocumentSimilarityTaskRequest](docs/DocumentSimilarityTaskRequest.md)
 - [DocumentStatus](docs/DocumentStatus.md)
 - [DocumentType](docs/DocumentType.md)
 - [DocumentUpdateRequest](docs/DocumentUpdateRequest.md)
 - [DriverSuccessResponse](docs/DriverSuccessResponse.md)
 - [DriverType](docs/DriverType.md)
 - [FTStatus](docs/FTStatus.md)
 - [FTType](docs/FTType.md)
 - [FailedFaqItem](docs/FailedFaqItem.md)
 - [FaqBulkDeleteRequest](docs/FaqBulkDeleteRequest.md)
 - [FaqBulkUpdateItem](docs/FaqBulkUpdateItem.md)
 - [FaqBulkUpdateRequest](docs/FaqBulkUpdateRequest.md)
 - [FaqCreateRequest](docs/FaqCreateRequest.md)
 - [FaqImportResponse](docs/FaqImportResponse.md)
 - [FaqResponse](docs/FaqResponse.md)
 - [FaqSearchRequest](docs/FaqSearchRequest.md)
 - [FaqStatus](docs/FaqStatus.md)
 - [FaqType](docs/FaqType.md)
 - [FaqUpdateRequest](docs/FaqUpdateRequest.md)
 - [FeedbackChartResponse](docs/FeedbackChartResponse.md)
 - [FileUploadResponse](docs/FileUploadResponse.md)
 - [FlowAssistantAIModel](docs/FlowAssistantAIModel.md)
 - [FlowAssistantAddComponentMetadata](docs/FlowAssistantAddComponentMetadata.md)
 - [FlowAssistantAddConnectionMetadata](docs/FlowAssistantAddConnectionMetadata.md)
 - [FlowAssistantCreateBlankFlowMetadata](docs/FlowAssistantCreateBlankFlowMetadata.md)
 - [FlowAssistantDeleteComponentMetadata](docs/FlowAssistantDeleteComponentMetadata.md)
 - [FlowAssistantDeleteConnectionMetadata](docs/FlowAssistantDeleteConnectionMetadata.md)
 - [FlowAssistantInvokeRequest](docs/FlowAssistantInvokeRequest.md)
 - [FlowAssistantSessionCreateRequest](docs/FlowAssistantSessionCreateRequest.md)
 - [FlowAssistantUpdateComponentMetadata](docs/FlowAssistantUpdateComponentMetadata.md)
 - [FlowBatchArtefactInfo](docs/FlowBatchArtefactInfo.md)
 - [FlowBatchColumnDefinition](docs/FlowBatchColumnDefinition.md)
 - [FlowBatchFilteredExecuteRequest](docs/FlowBatchFilteredExecuteRequest.md)
 - [FlowBatchRowCreateRequest](docs/FlowBatchRowCreateRequest.md)
 - [FlowBatchRowResponse](docs/FlowBatchRowResponse.md)
 - [FlowBatchRowStatus](docs/FlowBatchRowStatus.md)
 - [FlowBatchRowUpdateRequest](docs/FlowBatchRowUpdateRequest.md)
 - [FlowBatchRowsBulkCreateRequest](docs/FlowBatchRowsBulkCreateRequest.md)
 - [FlowBatchRunCreateRequest](docs/FlowBatchRunCreateRequest.md)
 - [FlowBatchRunDetailResponse](docs/FlowBatchRunDetailResponse.md)
 - [FlowBatchRunResponse](docs/FlowBatchRunResponse.md)
 - [FlowBatchRunStatus](docs/FlowBatchRunStatus.md)
 - [FlowBatchRunUpdateRequest](docs/FlowBatchRunUpdateRequest.md)
 - [FlowBatchSearchRequest](docs/FlowBatchSearchRequest.md)
 - [FlowBranch](docs/FlowBranch.md)
 - [FlowBulkCategoryUpdateItem](docs/FlowBulkCategoryUpdateItem.md)
 - [FlowBulkDeleteRequest](docs/FlowBulkDeleteRequest.md)
 - [FlowBulkUpdateRequest](docs/FlowBulkUpdateRequest.md)
 - [FlowCategoryCreateRequest](docs/FlowCategoryCreateRequest.md)
 - [FlowCategoryResponse](docs/FlowCategoryResponse.md)
 - [FlowCategorySearchRequest](docs/FlowCategorySearchRequest.md)
 - [FlowCommitRequest](docs/FlowCommitRequest.md)
 - [FlowCommitResponse](docs/FlowCommitResponse.md)
 - [FlowConfig](docs/FlowConfig.md)
 - [FlowCreate](docs/FlowCreate.md)
 - [FlowCronCreateRequest](docs/FlowCronCreateRequest.md)
 - [FlowCronResponse](docs/FlowCronResponse.md)
 - [FlowCronSearchRequest](docs/FlowCronSearchRequest.md)
 - [FlowCronStatus](docs/FlowCronStatus.md)
 - [FlowCronUpdateRequest](docs/FlowCronUpdateRequest.md)
 - [FlowDetailResponse](docs/FlowDetailResponse.md)
 - [FlowEngineVersion](docs/FlowEngineVersion.md)
 - [FlowEventActionType](docs/FlowEventActionType.md)
 - [FlowEventsSearchRequest](docs/FlowEventsSearchRequest.md)
 - [FlowEventsSearchResponse](docs/FlowEventsSearchResponse.md)
 - [FlowHuntProductSlug](docs/FlowHuntProductSlug.md)
 - [FlowInvokeRequest](docs/FlowInvokeRequest.md)
 - [FlowMessageFeedbackRequest](docs/FlowMessageFeedbackRequest.md)
 - [FlowMessageFeedbackResponse](docs/FlowMessageFeedbackResponse.md)
 - [FlowNode](docs/FlowNode.md)
 - [FlowNodeData](docs/FlowNodeData.md)
 - [FlowResponse](docs/FlowResponse.md)
 - [FlowSearchRequest](docs/FlowSearchRequest.md)
 - [FlowSessionAgentCotMetadata](docs/FlowSessionAgentCotMetadata.md)
 - [FlowSessionAgentInitializedMetadata](docs/FlowSessionAgentInitializedMetadata.md)
 - [FlowSessionArtefactContentResponse](docs/FlowSessionArtefactContentResponse.md)
 - [FlowSessionArtefactInfo](docs/FlowSessionArtefactInfo.md)
 - [FlowSessionArtefactsMetadata](docs/FlowSessionArtefactsMetadata.md)
 - [FlowSessionAttachmentMetadata](docs/FlowSessionAttachmentMetadata.md)
 - [FlowSessionCreateFromFlowRequest](docs/FlowSessionCreateFromFlowRequest.md)
 - [FlowSessionCreateRequest](docs/FlowSessionCreateRequest.md)
 - [FlowSessionEvaluateClientJsMetadata](docs/FlowSessionEvaluateClientJsMetadata.md)
 - [FlowSessionEvent](docs/FlowSessionEvent.md)
 - [FlowSessionFileAccessRequiredMetadata](docs/FlowSessionFileAccessRequiredMetadata.md)
 - [FlowSessionHITLApprovalMetadata](docs/FlowSessionHITLApprovalMetadata.md)
 - [FlowSessionHookRequest](docs/FlowSessionHookRequest.md)
 - [FlowSessionHookWaitingMetadata](docs/FlowSessionHookWaitingMetadata.md)
 - [FlowSessionIntegrationMissingMetadata](docs/FlowSessionIntegrationMissingMetadata.md)
 - [FlowSessionInvocationResponse](docs/FlowSessionInvocationResponse.md)
 - [FlowSessionInvokeRequest](docs/FlowSessionInvokeRequest.md)
 - [FlowSessionLoadingMetadata](docs/FlowSessionLoadingMetadata.md)
 - [FlowSessionMessageFeedbackMetadata](docs/FlowSessionMessageFeedbackMetadata.md)
 - [FlowSessionMessageMetadata](docs/FlowSessionMessageMetadata.md)
 - [FlowSessionResponse](docs/FlowSessionResponse.md)
 - [FlowSessionResumeHookRequest](docs/FlowSessionResumeHookRequest.md)
 - [FlowSessionStatus](docs/FlowSessionStatus.md)
 - [FlowSessionSubagentPromptMetadata](docs/FlowSessionSubagentPromptMetadata.md)
 - [FlowSessionTaskResponseMetadata](docs/FlowSessionTaskResponseMetadata.md)
 - [FlowSessionTodoListMetadata](docs/FlowSessionTodoListMetadata.md)
 - [FlowSessionToolCallMetadata](docs/FlowSessionToolCallMetadata.md)
 - [FlowSessionV3FlowAssistantInitMetadata](docs/FlowSessionV3FlowAssistantInitMetadata.md)
 - [FlowSessionV3ToolCallEndMetadata](docs/FlowSessionV3ToolCallEndMetadata.md)
 - [FlowSessionV3ToolCallStartMetadata](docs/FlowSessionV3ToolCallStartMetadata.md)
 - [FlowSessionVariablesRequest](docs/FlowSessionVariablesRequest.md)
 - [FlowSessionVariablesResponse](docs/FlowSessionVariablesResponse.md)
 - [FlowSessionViewResponse](docs/FlowSessionViewResponse.md)
 - [FlowSessionViewSearchRequest](docs/FlowSessionViewSearchRequest.md)
 - [FlowSessionViewUpdateRequest](docs/FlowSessionViewUpdateRequest.md)
 - [FlowType](docs/FlowType.md)
 - [FlowUpdate](docs/FlowUpdate.md)
 - [FlowValidateRequest](docs/FlowValidateRequest.md)
 - [FlowValidationError](docs/FlowValidationError.md)
 - [FlowValidationResponse](docs/FlowValidationResponse.md)
 - [FlowVersionHistoryResponse](docs/FlowVersionHistoryResponse.md)
 - [GeneralMCPSubserverCapabilitiesResponse](docs/GeneralMCPSubserverCapabilitiesResponse.md)
 - [GeneralMCPSubserverResponse](docs/GeneralMCPSubserverResponse.md)
 - [GenerateAgentConfigRequest](docs/GenerateAgentConfigRequest.md)
 - [GenerateAgentConfigStartResponse](docs/GenerateAgentConfigStartResponse.md)
 - [GetNodeRequest](docs/GetNodeRequest.md)
 - [GitHubRepoResponse](docs/GitHubRepoResponse.md)
 - [GitHubReposResponse](docs/GitHubReposResponse.md)
 - [GitLabBranchResponse](docs/GitLabBranchResponse.md)
 - [GitLabBranchesResponse](docs/GitLabBranchesResponse.md)
 - [GitLabProjectResponse](docs/GitLabProjectResponse.md)
 - [GitLabProjectsResponse](docs/GitLabProjectsResponse.md)
 - [GoogleAdsActionType](docs/GoogleAdsActionType.md)
 - [GoogleAdsAnalyzeKeywordsRequest](docs/GoogleAdsAnalyzeKeywordsRequest.md)
 - [GoogleAdsCampaignResponse](docs/GoogleAdsCampaignResponse.md)
 - [GoogleAdsCampaignStatus](docs/GoogleAdsCampaignStatus.md)
 - [GoogleAdsCampaignUpdateRequest](docs/GoogleAdsCampaignUpdateRequest.md)
 - [GoogleAdsCampaignsResponse](docs/GoogleAdsCampaignsResponse.md)
 - [GoogleAdsCampaignsSearchRequest](docs/GoogleAdsCampaignsSearchRequest.md)
 - [GoogleAdsCustomerResponse](docs/GoogleAdsCustomerResponse.md)
 - [GoogleAdsCustomerUpdateRequest](docs/GoogleAdsCustomerUpdateRequest.md)
 - [GoogleAdsCustomersResponse](docs/GoogleAdsCustomersResponse.md)
 - [GoogleAdsCustomersSearchRequest](docs/GoogleAdsCustomersSearchRequest.md)
 - [GoogleAdsGroupResponse](docs/GoogleAdsGroupResponse.md)
 - [GoogleAdsGroupStatus](docs/GoogleAdsGroupStatus.md)
 - [GoogleAdsGroupUpdateRequest](docs/GoogleAdsGroupUpdateRequest.md)
 - [GoogleAdsGroupsResponse](docs/GoogleAdsGroupsResponse.md)
 - [GoogleAdsGroupsSearchRequest](docs/GoogleAdsGroupsSearchRequest.md)
 - [GoogleAdsKeywordAddRequest](docs/GoogleAdsKeywordAddRequest.md)
 - [GoogleAdsKeywordRecommendation](docs/GoogleAdsKeywordRecommendation.md)
 - [GoogleAdsKeywordRemoveRequest](docs/GoogleAdsKeywordRemoveRequest.md)
 - [GoogleAdsMatchType](docs/GoogleAdsMatchType.md)
 - [GoogleAdsRecommendation](docs/GoogleAdsRecommendation.md)
 - [GoogleAdsRecommendationConfidence](docs/GoogleAdsRecommendationConfidence.md)
 - [GoogleAdsRecommendationStatus](docs/GoogleAdsRecommendationStatus.md)
 - [GoogleAdsRecommendationType](docs/GoogleAdsRecommendationType.md)
 - [GoogleAdsRecommendationsRequest](docs/GoogleAdsRecommendationsRequest.md)
 - [GoogleAllowedDirectoriesRequest](docs/GoogleAllowedDirectoriesRequest.md)
 - [GoogleAllowedDirectoriesResponse](docs/GoogleAllowedDirectoriesResponse.md)
 - [GoogleCalendarResponse](docs/GoogleCalendarResponse.md)
 - [GoogleCalendarsResponse](docs/GoogleCalendarsResponse.md)
 - [GoogleDriveFolderResponse](docs/GoogleDriveFolderResponse.md)
 - [GoogleDriveFoldersResponse](docs/GoogleDriveFoldersResponse.md)
 - [GooglePickerTokenResponse](docs/GooglePickerTokenResponse.md)
 - [GoogleSheetResponse](docs/GoogleSheetResponse.md)
 - [GoogleSheetsResponse](docs/GoogleSheetsResponse.md)
 - [GroupingPeriod](docs/GroupingPeriod.md)
 - [HITLRespondRequest](docs/HITLRespondRequest.md)
 - [HTTPValidationError](docs/HTTPValidationError.md)
 - [HubSpotActorIdResponse](docs/HubSpotActorIdResponse.md)
 - [HubSpotActorsResponse](docs/HubSpotActorsResponse.md)
 - [HumanAgentSender](docs/HumanAgentSender.md)
 - [ImageConvertRequest](docs/ImageConvertRequest.md)
 - [ImageFTCreateRequest](docs/ImageFTCreateRequest.md)
 - [ImageFTResponse](docs/ImageFTResponse.md)
 - [ImageFTSearchRequest](docs/ImageFTSearchRequest.md)
 - [ImageFTUpdateRequest](docs/ImageFTUpdateRequest.md)
 - [ImageInferenceRequest](docs/ImageInferenceRequest.md)
 - [ImageInferenceResponse](docs/ImageInferenceResponse.md)
 - [ImageInferenceResultResponse](docs/ImageInferenceResultResponse.md)
 - [ImageInferenceScheduleResponse](docs/ImageInferenceScheduleResponse.md)
 - [ImageInferenceScrollResponse](docs/ImageInferenceScrollResponse.md)
 - [ImageOptimizeRequest](docs/ImageOptimizeRequest.md)
 - [ImagePromptGenerationRequest](docs/ImagePromptGenerationRequest.md)
 - [ImagePromptResponse](docs/ImagePromptResponse.md)
 - [InferenceFileType](docs/InferenceFileType.md)
 - [InferenceHistorySearchRequest](docs/InferenceHistorySearchRequest.md)
 - [InferenceHistorySearchRequestSearchAfterInner](docs/InferenceHistorySearchRequestSearchAfterInner.md)
 - [InhouseAttachment](docs/InhouseAttachment.md)
 - [InitialIssueSeed](docs/InitialIssueSeed.md)
 - [InstagramProfileInformationResponse](docs/InstagramProfileInformationResponse.md)
 - [IntegrationCategory](docs/IntegrationCategory.md)
 - [IntegrationDetailResponse](docs/IntegrationDetailResponse.md)
 - [IntegrationFlowResponse](docs/IntegrationFlowResponse.md)
 - [IntegrationGatewayResponse](docs/IntegrationGatewayResponse.md)
 - [IntegrationResponse](docs/IntegrationResponse.md)
 - [IntegrationSearchRequest](docs/IntegrationSearchRequest.md)
 - [IntegrationSlug](docs/IntegrationSlug.md)
 - [JiraAssigneeResponse](docs/JiraAssigneeResponse.md)
 - [JiraAssigneesResponse](docs/JiraAssigneesResponse.md)
 - [JiraIssueResponse](docs/JiraIssueResponse.md)
 - [JiraIssuesResponse](docs/JiraIssuesResponse.md)
 - [JiraProjectResponse](docs/JiraProjectResponse.md)
 - [JiraProjectsResponse](docs/JiraProjectsResponse.md)
 - [JiraTransitionResponse](docs/JiraTransitionResponse.md)
 - [JiraTransitionsResponse](docs/JiraTransitionsResponse.md)
 - [JiraWebhookResponse](docs/JiraWebhookResponse.md)
 - [JiraWebhooksResponse](docs/JiraWebhooksResponse.md)
 - [LangfuseRequest](docs/LangfuseRequest.md)
 - [LogEntryLevel](docs/LogEntryLevel.md)
 - [LogEntryType](docs/LogEntryType.md)
 - [LogResponse](docs/LogResponse.md)
 - [LogsSearchRequest](docs/LogsSearchRequest.md)
 - [MCPCapabilityBinding](docs/MCPCapabilityBinding.md)
 - [MCPConnectorAuthPayload](docs/MCPConnectorAuthPayload.md)
 - [MCPConnectorCreateRequest](docs/MCPConnectorCreateRequest.md)
 - [MCPConnectorResponse](docs/MCPConnectorResponse.md)
 - [MCPConnectorSearchRequest](docs/MCPConnectorSearchRequest.md)
 - [MCPConnectorTestResponse](docs/MCPConnectorTestResponse.md)
 - [MCPConnectorTestTool](docs/MCPConnectorTestTool.md)
 - [MCPConnectorUpdateRequest](docs/MCPConnectorUpdateRequest.md)
 - [MCPServerBulkDeleteRequest](docs/MCPServerBulkDeleteRequest.md)
 - [MCPServerCreateRequest](docs/MCPServerCreateRequest.md)
 - [MCPServerResponse](docs/MCPServerResponse.md)
 - [MCPServerSearchRequest](docs/MCPServerSearchRequest.md)
 - [MCPSubServerBinding](docs/MCPSubServerBinding.md)
 - [ManualSessionClosedResponse](docs/ManualSessionClosedResponse.md)
 - [MatchFilter](docs/MatchFilter.md)
 - [MemoryDocumentProcessRequest](docs/MemoryDocumentProcessRequest.md)
 - [MemoryDocumentUploadResponse](docs/MemoryDocumentUploadResponse.md)
 - [MemoryMessageResponse](docs/MemoryMessageResponse.md)
 - [MemoryNodeDetailResponse](docs/MemoryNodeDetailResponse.md)
 - [MemoryNodeNameSearchRequest](docs/MemoryNodeNameSearchRequest.md)
 - [MemoryNodePathSearchRequest](docs/MemoryNodePathSearchRequest.md)
 - [MemoryNodeResponse](docs/MemoryNodeResponse.md)
 - [MemorySearchRequest](docs/MemorySearchRequest.md)
 - [MemorySearchResponse](docs/MemorySearchResponse.md)
 - [MerchantMetadata](docs/MerchantMetadata.md)
 - [MessageFeedback](docs/MessageFeedback.md)
 - [MessageType](docs/MessageType.md)
 - [Metadata](docs/Metadata.md)
 - [ModelCapabilitiesResponse](docs/ModelCapabilitiesResponse.md)
 - [ModelCategoryResponse](docs/ModelCategoryResponse.md)
 - [ModelLimitsResponse](docs/ModelLimitsResponse.md)
 - [ModelResponse](docs/ModelResponse.md)
 - [NodeDetailRequest](docs/NodeDetailRequest.md)
 - [NodeUpdateRequest](docs/NodeUpdateRequest.md)
 - [ObservabilityDriverResponse](docs/ObservabilityDriverResponse.md)
 - [OllamaListModelsRequest](docs/OllamaListModelsRequest.md)
 - [OllamaListModelsResponse](docs/OllamaListModelsResponse.md)
 - [OnboardingPrimaryGoal](docs/OnboardingPrimaryGoal.md)
 - [OnboardingStateResponse](docs/OnboardingStateResponse.md)
 - [OptimizedPromptResponse](docs/OptimizedPromptResponse.md)
 - [Pagination](docs/Pagination.md)
 - [PerDayFeedback](docs/PerDayFeedback.md)
 - [PerDaySessionDurationResponse](docs/PerDaySessionDurationResponse.md)
 - [PhotoAIEffectResponse](docs/PhotoAIEffectResponse.md)
 - [PhotoAIStyleResponse](docs/PhotoAIStyleResponse.md)
 - [PhotoAITemplateResponse](docs/PhotoAITemplateResponse.md)
 - [PointerType](docs/PointerType.md)
 - [PowerBIWorkspaceResponse](docs/PowerBIWorkspaceResponse.md)
 - [PowerBIWorkspacesResponse](docs/PowerBIWorkspacesResponse.md)
 - [ProjectInboxEntryResponse](docs/ProjectInboxEntryResponse.md)
 - [ProjectInboxSearchRequest](docs/ProjectInboxSearchRequest.md)
 - [ProjectInboxSearchResponse](docs/ProjectInboxSearchResponse.md)
 - [ProjectInboxUnreadCountResponse](docs/ProjectInboxUnreadCountResponse.md)
 - [ProjectIssueCommentArtefactResponse](docs/ProjectIssueCommentArtefactResponse.md)
 - [ProjectIssueCommentCreate](docs/ProjectIssueCommentCreate.md)
 - [ProjectIssueCommentResponse](docs/ProjectIssueCommentResponse.md)
 - [ProjectIssueCreate](docs/ProjectIssueCreate.md)
 - [ProjectIssueResponse](docs/ProjectIssueResponse.md)
 - [ProjectIssueSearchRequest](docs/ProjectIssueSearchRequest.md)
 - [ProjectIssueSearchResponse](docs/ProjectIssueSearchResponse.md)
 - [ProjectIssueTagCreate](docs/ProjectIssueTagCreate.md)
 - [ProjectIssueTagResponse](docs/ProjectIssueTagResponse.md)
 - [ProjectIssueTagSearchRequest](docs/ProjectIssueTagSearchRequest.md)
 - [ProjectIssueTagUpdate](docs/ProjectIssueTagUpdate.md)
 - [ProjectIssueUpdate](docs/ProjectIssueUpdate.md)
 - [PromptCategoryCreateRequest](docs/PromptCategoryCreateRequest.md)
 - [PromptCategoryResponse](docs/PromptCategoryResponse.md)
 - [PromptCategorySearchRequest](docs/PromptCategorySearchRequest.md)
 - [PromptCategoryUpdateRequest](docs/PromptCategoryUpdateRequest.md)
 - [PromptCreateRequest](docs/PromptCreateRequest.md)
 - [PromptOptimizerRequest](docs/PromptOptimizerRequest.md)
 - [PromptResponse](docs/PromptResponse.md)
 - [PromptSearchRequest](docs/PromptSearchRequest.md)
 - [PromptUpdateRequest](docs/PromptUpdateRequest.md)
 - [QuerySimilarityRequest](docs/QuerySimilarityRequest.md)
 - [QuerySimilarityTaskRequest](docs/QuerySimilarityTaskRequest.md)
 - [RangeFilter](docs/RangeFilter.md)
 - [RequiredIntegration](docs/RequiredIntegration.md)
 - [Role](docs/Role.md)
 - [ScheduleBulkDeleteRequest](docs/ScheduleBulkDeleteRequest.md)
 - [ScheduleBulkRunRequest](docs/ScheduleBulkRunRequest.md)
 - [ScheduleBulkUpdateItem](docs/ScheduleBulkUpdateItem.md)
 - [ScheduleBulkUpdateRequest](docs/ScheduleBulkUpdateRequest.md)
 - [ScheduleCreateRequest](docs/ScheduleCreateRequest.md)
 - [ScheduleFrequency](docs/ScheduleFrequency.md)
 - [ScheduleResponse](docs/ScheduleResponse.md)
 - [ScheduleSearchRequest](docs/ScheduleSearchRequest.md)
 - [ScheduleStatus](docs/ScheduleStatus.md)
 - [ScheduleType](docs/ScheduleType.md)
 - [ScheduleUpdateRequest](docs/ScheduleUpdateRequest.md)
 - [ScheduleUrlDeleteRequest](docs/ScheduleUrlDeleteRequest.md)
 - [ScheduleUrlDetailResponse](docs/ScheduleUrlDetailResponse.md)
 - [ScheduleUrlResponse](docs/ScheduleUrlResponse.md)
 - [ScheduleUrlSearchRequest](docs/ScheduleUrlSearchRequest.md)
 - [ScreenshotRequest](docs/ScreenshotRequest.md)
 - [ScreenshotResponse](docs/ScreenshotResponse.md)
 - [SearchType](docs/SearchType.md)
 - [SerpClusterAddQueryRequest](docs/SerpClusterAddQueryRequest.md)
 - [SerpClusterAddQueryRequests](docs/SerpClusterAddQueryRequests.md)
 - [SerpClusterBestGroupsRequest](docs/SerpClusterBestGroupsRequest.md)
 - [SerpClusterGroupIntersectionsRequest](docs/SerpClusterGroupIntersectionsRequest.md)
 - [SerpClusterGroupSearchRequest](docs/SerpClusterGroupSearchRequest.md)
 - [SerpClusterGroupSubClustersRequest](docs/SerpClusterGroupSubClustersRequest.md)
 - [SerpClusterKeywordIntersectionsRequest](docs/SerpClusterKeywordIntersectionsRequest.md)
 - [SerpClusterKeywordResponse](docs/SerpClusterKeywordResponse.md)
 - [SerpGroupIntersection](docs/SerpGroupIntersection.md)
 - [SerpKeyword](docs/SerpKeyword.md)
 - [SerpKeywordRelation](docs/SerpKeywordRelation.md)
 - [SerpQueryRequest](docs/SerpQueryRequest.md)
 - [SerpSearchEngineType](docs/SerpSearchEngineType.md)
 - [SerpSearchRequest](docs/SerpSearchRequest.md)
 - [SerpSearchRequests](docs/SerpSearchRequests.md)
 - [SerpSubclusterKeywordsResponse](docs/SerpSubclusterKeywordsResponse.md)
 - [SerpVolumeRequest](docs/SerpVolumeRequest.md)
 - [ShopRedactPayload](docs/ShopRedactPayload.md)
 - [ShopifyIntegrationResponse](docs/ShopifyIntegrationResponse.md)
 - [SlackChannelResponse](docs/SlackChannelResponse.md)
 - [SlackWorkspaceResponse](docs/SlackWorkspaceResponse.md)
 - [SmtpEncryption](docs/SmtpEncryption.md)
 - [SortDirection](docs/SortDirection.md)
 - [Source](docs/Source.md)
 - [SubscriptionPlan](docs/SubscriptionPlan.md)
 - [SuggestionResponse](docs/SuggestionResponse.md)
 - [SystemMessageMetadata](docs/SystemMessageMetadata.md)
 - [TagCreateRequest](docs/TagCreateRequest.md)
 - [TagResponse](docs/TagResponse.md)
 - [TagSearchRequest](docs/TagSearchRequest.md)
 - [TagUpdateRequest](docs/TagUpdateRequest.md)
 - [TaskResponse](docs/TaskResponse.md)
 - [TaskStatus](docs/TaskStatus.md)
 - [TeamPreview](docs/TeamPreview.md)
 - [TermFilter](docs/TermFilter.md)
 - [TermsFilter](docs/TermsFilter.md)
 - [TodoItem](docs/TodoItem.md)
 - [ToolCallFeedbackResponse](docs/ToolCallFeedbackResponse.md)
 - [ToolFeedback](docs/ToolFeedback.md)
 - [TotalFeedback](docs/TotalFeedback.md)
 - [TrackingClickIdNames](docs/TrackingClickIdNames.md)
 - [TrackingEventCreateRequest](docs/TrackingEventCreateRequest.md)
 - [TrackingEventCreateRequests](docs/TrackingEventCreateRequests.md)
 - [TrackingEventData](docs/TrackingEventData.md)
 - [TrackingEventResponse](docs/TrackingEventResponse.md)
 - [TrackingEventSearchRequest](docs/TrackingEventSearchRequest.md)
 - [TrackingEventsResponse](docs/TrackingEventsResponse.md)
 - [TrackingLinkCreateRequest](docs/TrackingLinkCreateRequest.md)
 - [TrackingLinkResponse](docs/TrackingLinkResponse.md)
 - [TrackingLinkSearchRequest](docs/TrackingLinkSearchRequest.md)
 - [TrackingLinksCreateRequest](docs/TrackingLinksCreateRequest.md)
 - [TrackingLinksResponse](docs/TrackingLinksResponse.md)
 - [TrackingSourceCreateRequest](docs/TrackingSourceCreateRequest.md)
 - [TrackingSourceResponse](docs/TrackingSourceResponse.md)
 - [TrackingSourceSearchRequest](docs/TrackingSourceSearchRequest.md)
 - [TrackingSourceTypes](docs/TrackingSourceTypes.md)
 - [TrackingSourcesResponse](docs/TrackingSourcesResponse.md)
 - [TransactionType](docs/TransactionType.md)
 - [TranscriptTaskRequest](docs/TranscriptTaskRequest.md)
 - [TriggerResponse](docs/TriggerResponse.md)
 - [TriggerType](docs/TriggerType.md)
 - [UrlScreenshotResponse](docs/UrlScreenshotResponse.md)
 - [UserDocumentStatus](docs/UserDocumentStatus.md)
 - [UserResponse](docs/UserResponse.md)
 - [V3ExclusiveGroupResponse](docs/V3ExclusiveGroupResponse.md)
 - [V3ToolListResponse](docs/V3ToolListResponse.md)
 - [V3ToolParameterResponse](docs/V3ToolParameterResponse.md)
 - [V3ToolResponse](docs/V3ToolResponse.md)
 - [ValidationError](docs/ValidationError.md)
 - [ValidationErrorLocInner](docs/ValidationErrorLocInner.md)
 - [VectorDocumentResponse](docs/VectorDocumentResponse.md)
 - [VectorDocumentType](docs/VectorDocumentType.md)
 - [VectorDocumentsTaskResponse](docs/VectorDocumentsTaskResponse.md)
 - [WixMemberResponse](docs/WixMemberResponse.md)
 - [WixMembersResponse](docs/WixMembersResponse.md)
 - [WordPressCategoryResponse](docs/WordPressCategoryResponse.md)
 - [WordPressSiteResponse](docs/WordPressSiteResponse.md)
 - [WordPressTagsResponse](docs/WordPressTagsResponse.md)
 - [WorkspaceAutoRechargeRequest](docs/WorkspaceAutoRechargeRequest.md)
 - [WorkspaceCreateRequest](docs/WorkspaceCreateRequest.md)
 - [WorkspaceCreditAlertThresholdRequest](docs/WorkspaceCreditAlertThresholdRequest.md)
 - [WorkspaceCreditLimitRequest](docs/WorkspaceCreditLimitRequest.md)
 - [WorkspaceResponse](docs/WorkspaceResponse.md)
 - [WorkspaceRole](docs/WorkspaceRole.md)
 - [WorkspaceSearchRequest](docs/WorkspaceSearchRequest.md)
 - [WorkspaceUpdateRequest](docs/WorkspaceUpdateRequest.md)
 - [WorkspaceUserCreateRequest](docs/WorkspaceUserCreateRequest.md)
 - [WorkspaceUserResponse](docs/WorkspaceUserResponse.md)
 - [WorkspaceUserUpdateRequest](docs/WorkspaceUserUpdateRequest.md)
 - [WorkspaceUsersSearchRequest](docs/WorkspaceUsersSearchRequest.md)
 - [YoutubeContent](docs/YoutubeContent.md)
 - [YoutubeTranscriptRequest](docs/YoutubeTranscriptRequest.md)
 - [YoutubeTranscriptResponse](docs/YoutubeTranscriptResponse.md)
 - [ZendeskKBCategoryResponse](docs/ZendeskKBCategoryResponse.md)
 - [ZendeskKBLabelResponse](docs/ZendeskKBLabelResponse.md)
 - [ZendeskKBSectionResponse](docs/ZendeskKBSectionResponse.md)


<a id="documentation-for-authorization"></a>
## Documentation For Authorization


Authentication schemes defined for the API:
<a id="APIKeyHeader"></a>
### APIKeyHeader

- **Type**: API key
- **API key parameter name**: Api-Key
- **Location**: HTTP header

<a id="HTTPBearer"></a>
### HTTPBearer

- **Type**: Bearer authentication

