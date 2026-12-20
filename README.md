## flowhunt@4.1.1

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
npm install flowhunt@4.1.1 --save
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
*AIStudioMCPApi* | [**getAistudioMcpConnection**](docs/AIStudioMCPApi.md#getaistudiomcpconnection) | **GET** /v2/aistudio/mcp | Get Aistudio Mcp Connection
*AIStudioMCPApi* | [**listAistudioMcpConnections**](docs/AIStudioMCPApi.md#listaistudiomcpconnections) | **GET** /v2/aistudio/mcp/connections | List Aistudio Mcp Connections
*AIStudioMCPApi* | [**revokeAistudioMcpConnection**](docs/AIStudioMCPApi.md#revokeaistudiomcpconnection) | **DELETE** /v2/aistudio/mcp/connections/{connection_id} | Revoke Aistudio Mcp Connection
*AIStudioOnboardingApi* | [**generateAistudioSystemPrompt**](docs/AIStudioOnboardingApi.md#generateaistudiosystemprompt) | **POST** /v2/aistudio/onboarding/generate-system-prompt | Generate Aistudio System Prompt
*AgentGridsApi* | [**bulkDeleteAgentGridRows**](docs/AgentGridsApi.md#bulkdeleteagentgridrows) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk-delete | Bulk-delete rows
*AgentGridsApi* | [**createAgentGrid**](docs/AgentGridsApi.md#createagentgrid) | **POST** /v2/agent_grids/ | Create a Flow Table
*AgentGridsApi* | [**deleteAgentGrid**](docs/AgentGridsApi.md#deleteagentgrid) | **DELETE** /v2/agent_grids/{agent_grid_id} | Delete a Flow Table
*AgentGridsApi* | [**deleteAgentGridRow**](docs/AgentGridsApi.md#deleteagentgridrow) | **DELETE** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Delete a row
*AgentGridsApi* | [**getAgentGrid**](docs/AgentGridsApi.md#getagentgrid) | **GET** /v2/agent_grids/{agent_grid_id} | Get a Flow Table
*AgentGridsApi* | [**getAgentGridCsvExportStatus**](docs/AgentGridsApi.md#getagentgridcsvexportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/export-csv/{task_id} | Poll async CSV export status
*AgentGridsApi* | [**getImportStatus**](docs/AgentGridsApi.md#getimportstatus) | **GET** /v2/agent_grids/{agent_grid_id}/import-status/{import_id} | Get import status
*AgentGridsApi* | [**importAgentGridCsv**](docs/AgentGridsApi.md#importagentgridcsv) | **POST** /v2/agent_grids/{agent_grid_id}/import-csv | Import CSV
*AgentGridsApi* | [**insertRow**](docs/AgentGridsApi.md#insertrow) | **POST** /v2/agent_grids/{agent_grid_id}/rows | Insert a row
*AgentGridsApi* | [**insertRowsBulk**](docs/AgentGridsApi.md#insertrowsbulk) | **POST** /v2/agent_grids/{agent_grid_id}/rows/bulk | Bulk insert rows
*AgentGridsApi* | [**listAgentGrids**](docs/AgentGridsApi.md#listagentgrids) | **GET** /v2/agent_grids/ | List all Flow Tables
*AgentGridsApi* | [**searchAgentGrids**](docs/AgentGridsApi.md#searchagentgrids) | **POST** /v2/agent_grids/search | Search Flow Tables
*AgentGridsApi* | [**searchRows**](docs/AgentGridsApi.md#searchrows) | **POST** /v2/agent_grids/{agent_grid_id}/search | Search rows
*AgentGridsApi* | [**startAgentGridCsvExport**](docs/AgentGridsApi.md#startagentgridcsvexport) | **POST** /v2/agent_grids/{agent_grid_id}/export-csv | Start async CSV export
*AgentGridsApi* | [**updateAgentGrid**](docs/AgentGridsApi.md#updateagentgrid) | **PUT** /v2/agent_grids/{agent_grid_id} | Update a Flow Table
*AgentGridsApi* | [**updateAgentGridRow**](docs/AgentGridsApi.md#updateagentgridrow) | **PUT** /v2/agent_grids/{agent_grid_id}/rows/{row_id} | Update a row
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
*AmICitedAccessibilityReviewApi* | [**checkA11yReviewPage**](docs/AmICitedAccessibilityReviewApi.md#checka11yreviewpage) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/check | Check A11Y Review Page
*AmICitedAccessibilityReviewApi* | [**getA11yReviewPage**](docs/AmICitedAccessibilityReviewApi.md#geta11yreviewpage) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/page | Get A11Y Review Page
*AmICitedAccessibilityReviewApi* | [**listA11yReviews**](docs/AmICitedAccessibilityReviewApi.md#lista11yreviews) | **GET** /v2/amicited/domains/{domain_id}/a11y-review/pages | List A11Y Reviews
*AmICitedAccessibilityReviewApi* | [**scheduleA11yReview**](docs/AmICitedAccessibilityReviewApi.md#schedulea11yreview) | **POST** /v2/amicited/domains/{domain_id}/a11y-review/schedule | Schedule A11Y Review
*AmICitedAdminFingerprintsApi* | [**createFingerprint**](docs/AmICitedAdminFingerprintsApi.md#createfingerprint) | **POST** /v2/amicited/admin/fingerprints | Create Fingerprint
*AmICitedAdminFingerprintsApi* | [**deleteFingerprint**](docs/AmICitedAdminFingerprintsApi.md#deletefingerprint) | **DELETE** /v2/amicited/admin/fingerprints/{fingerprint_id} | Delete Fingerprint
*AmICitedAdminFingerprintsApi* | [**getHealthSummary**](docs/AmICitedAdminFingerprintsApi.md#gethealthsummary) | **GET** /v2/amicited/admin/fingerprints/health | Get Health Summary
*AmICitedAdminFingerprintsApi* | [**listFingerprints**](docs/AmICitedAdminFingerprintsApi.md#listfingerprints) | **GET** /v2/amicited/admin/fingerprints | List Fingerprints
*AmICitedAdminFingerprintsApi* | [**reactivateFingerprint**](docs/AmICitedAdminFingerprintsApi.md#reactivatefingerprint) | **POST** /v2/amicited/admin/fingerprints/{fingerprint_id}/reactivate | Reactivate Fingerprint
*AmICitedAdsRadarApi* | [**getAdsRadar**](docs/AmICitedAdsRadarApi.md#getadsradar) | **GET** /v2/amicited/analytics/ad-radar | Get Ads Radar
*AmICitedAnalyticsApi* | [**compareUrlCitationAnalysis**](docs/AmICitedAnalyticsApi.md#compareurlcitationanalysis) | **POST** /v2/amicited/analytics/prompt-citation-analysis/compare | Compare Url Citation Analysis
*AmICitedAnalyticsApi* | [**getCitationsTimeseries**](docs/AmICitedAnalyticsApi.md#getcitationstimeseries) | **GET** /v2/amicited/analytics/citations-timeseries | Get Citations Timeseries
*AmICitedAnalyticsApi* | [**getDashboardMetrics**](docs/AmICitedAnalyticsApi.md#getdashboardmetrics) | **GET** /v2/amicited/analytics/dashboard-metrics | Get Dashboard Metrics
*AmICitedAnalyticsApi* | [**getDomainSemanticMap**](docs/AmICitedAnalyticsApi.md#getdomainsemanticmap) | **GET** /v2/amicited/analytics/domain-semantic-map | Get Domain Semantic Map
*AmICitedAnalyticsApi* | [**getDomainSemanticMapStatus**](docs/AmICitedAnalyticsApi.md#getdomainsemanticmapstatus) | **GET** /v2/amicited/analytics/domain-semantic-map/status | Get Domain Semantic Map Status
*AmICitedAnalyticsApi* | [**getObservedAds**](docs/AmICitedAnalyticsApi.md#getobservedads) | **GET** /v2/amicited/analytics/observed-ads | Get Observed Ads
*AmICitedAnalyticsApi* | [**getPromptCitationAnalysis**](docs/AmICitedAnalyticsApi.md#getpromptcitationanalysis) | **GET** /v2/amicited/analytics/prompt-citation-analysis | Get Prompt Citation Analysis
*AmICitedAnalyticsApi* | [**getPromptCitationReport**](docs/AmICitedAnalyticsApi.md#getpromptcitationreport) | **GET** /v2/amicited/analytics/prompt-citation-analysis/report | Get Prompt Citation Report
*AmICitedAnalyticsApi* | [**getPromptCitedPageChanges**](docs/AmICitedAnalyticsApi.md#getpromptcitedpagechanges) | **GET** /v2/amicited/analytics/prompt-cited-page-changes | Get Prompt Cited Page Changes
*AmICitedAnalyticsApi* | [**getPromptDetail**](docs/AmICitedAnalyticsApi.md#getpromptdetail) | **GET** /v2/amicited/analytics/prompt-detail | Get Prompt Detail
*AmICitedAnalyticsApi* | [**getPromptResponseHistory**](docs/AmICitedAnalyticsApi.md#getpromptresponsehistory) | **GET** /v2/amicited/analytics/prompt-response-history | Get Prompt Response History
*AmICitedAnalyticsApi* | [**getPromptSemanticMap**](docs/AmICitedAnalyticsApi.md#getpromptsemanticmap) | **GET** /v2/amicited/analytics/prompt-semantic-map | Get Prompt Semantic Map
*AmICitedAnalyticsApi* | [**getPromptSemanticMapStatus**](docs/AmICitedAnalyticsApi.md#getpromptsemanticmapstatus) | **GET** /v2/amicited/analytics/prompt-semantic-map/status | Get Prompt Semantic Map Status
*AmICitedAnalyticsApi* | [**getPromptsMetrics**](docs/AmICitedAnalyticsApi.md#getpromptsmetrics) | **GET** /v2/amicited/analytics/prompts-metrics | Get Prompts Metrics
*AmICitedAnalyticsApi* | [**getSetupStatus**](docs/AmICitedAnalyticsApi.md#getsetupstatus) | **GET** /v2/amicited/analytics/setup-status | Get Setup Status
*AmICitedAnalyticsApi* | [**getShoppingMetrics**](docs/AmICitedAnalyticsApi.md#getshoppingmetrics) | **GET** /v2/amicited/analytics/shopping | Get Shopping Metrics
*AmICitedAnalyticsApi* | [**getSourceDetail**](docs/AmICitedAnalyticsApi.md#getsourcedetail) | **GET** /v2/amicited/analytics/source-detail | Get Source Detail
*AmICitedAnalyticsApi* | [**getSourceGroups**](docs/AmICitedAnalyticsApi.md#getsourcegroups) | **GET** /v2/amicited/analytics/sources-metrics/groups | Get Source Groups
*AmICitedAnalyticsApi* | [**getSourceUrls**](docs/AmICitedAnalyticsApi.md#getsourceurls) | **GET** /v2/amicited/analytics/sources-metrics/urls | Get Source Urls
*AmICitedAnalyticsApi* | [**getSourcesMetrics**](docs/AmICitedAnalyticsApi.md#getsourcesmetrics) | **GET** /v2/amicited/analytics/sources-metrics | Get Sources Metrics
*AmICitedAnalyticsApi* | [**listPromptCitationReports**](docs/AmICitedAnalyticsApi.md#listpromptcitationreports) | **GET** /v2/amicited/analytics/prompt-citation-analysis/reports | List Prompt Citation Reports
*AmICitedAnalyticsApi* | [**regenerateDomainSemanticMap**](docs/AmICitedAnalyticsApi.md#regeneratedomainsemanticmap) | **POST** /v2/amicited/analytics/domain-semantic-map/regenerate | Regenerate Domain Semantic Map
*AmICitedAnalyticsApi* | [**regeneratePromptSemanticMap**](docs/AmICitedAnalyticsApi.md#regeneratepromptsemanticmap) | **POST** /v2/amicited/analytics/prompt-semantic-map/regenerate | Regenerate Prompt Semantic Map
*AmICitedAnnotationReportsApi* | [**getAnnotationReportLedger**](docs/AmICitedAnnotationReportsApi.md#getannotationreportledger) | **GET** /v2/amicited/annotation-reports/ledger | Get Annotation Report Ledger
*AmICitedAnnotationReportsApi* | [**getAnnotationReportRollups**](docs/AmICitedAnnotationReportsApi.md#getannotationreportrollups) | **GET** /v2/amicited/annotation-reports/rollups | Get Annotation Report Rollups
*AmICitedAnnotationReportsApi* | [**getAnnotationReportSummary**](docs/AmICitedAnnotationReportsApi.md#getannotationreportsummary) | **GET** /v2/amicited/annotation-reports/summary | Get Annotation Report Summary
*AmICitedAnnotationsApi* | [**bulkMutateAnnotations**](docs/AmICitedAnnotationsApi.md#bulkmutateannotations) | **POST** /v2/amicited/annotations/bulk | Bulk Mutate Annotations
*AmICitedAnnotationsApi* | [**closeAnnotation**](docs/AmICitedAnnotationsApi.md#closeannotation) | **POST** /v2/amicited/annotations/{annotation_id}/close | Close Annotation
*AmICitedAnnotationsApi* | [**createAnnotation**](docs/AmICitedAnnotationsApi.md#createannotation) | **POST** /v2/amicited/annotations | Create Annotation
*AmICitedAnnotationsApi* | [**deleteAnnotation**](docs/AmICitedAnnotationsApi.md#deleteannotation) | **DELETE** /v2/amicited/annotations/{annotation_id} | Delete Annotation
*AmICitedAnnotationsApi* | [**getAnnotation**](docs/AmICitedAnnotationsApi.md#getannotation) | **GET** /v2/amicited/annotations/{annotation_id} | Get Annotation
*AmICitedAnnotationsApi* | [**getAnnotationBehaviour**](docs/AmICitedAnnotationsApi.md#getannotationbehaviour) | **GET** /v2/amicited/annotations/{annotation_id}/behaviour | Get Annotation Behaviour
*AmICitedAnnotationsApi* | [**getAnnotationMetricRegistry**](docs/AmICitedAnnotationsApi.md#getannotationmetricregistry) | **GET** /v2/amicited/annotations/metric-registry | Get Annotation Metric Registry
*AmICitedAnnotationsApi* | [**getAnnotationOverlay**](docs/AmICitedAnnotationsApi.md#getannotationoverlay) | **GET** /v2/amicited/annotations/overlay | Get Annotation Overlay
*AmICitedAnnotationsApi* | [**getAnnotationProgress**](docs/AmICitedAnnotationsApi.md#getannotationprogress) | **GET** /v2/amicited/annotations/{annotation_id}/progress | Get Annotation Progress
*AmICitedAnnotationsApi* | [**getAnnotationSparklines**](docs/AmICitedAnnotationsApi.md#getannotationsparklines) | **GET** /v2/amicited/annotations/sparklines | Get Annotation Sparklines
*AmICitedAnnotationsApi* | [**listAnnotations**](docs/AmICitedAnnotationsApi.md#listannotations) | **GET** /v2/amicited/annotations | List Annotations
*AmICitedAnnotationsApi* | [**reopenAnnotation**](docs/AmICitedAnnotationsApi.md#reopenannotation) | **POST** /v2/amicited/annotations/{annotation_id}/reopen | Reopen Annotation
*AmICitedAnnotationsApi* | [**resolveAnnotationCheckpoint**](docs/AmICitedAnnotationsApi.md#resolveannotationcheckpoint) | **POST** /v2/amicited/annotations/{annotation_id}/checkpoints/{checkpoint_id}/resolve | Resolve Annotation Checkpoint
*AmICitedAnnotationsApi* | [**updateAnnotation**](docs/AmICitedAnnotationsApi.md#updateannotation) | **PATCH** /v2/amicited/annotations/{annotation_id} | Update Annotation
*AmICitedArticlesApi* | [**deleteAmicitedArticle**](docs/AmICitedArticlesApi.md#deleteamicitedarticle) | **DELETE** /v2/amicited/articles/{article_id} | Delete Amicited Article
*AmICitedArticlesApi* | [**exportAmicitedArticle**](docs/AmICitedArticlesApi.md#exportamicitedarticle) | **GET** /v2/amicited/articles/{article_id}/export | Export Amicited Article
*AmICitedArticlesApi* | [**generateAmicitedArticle**](docs/AmICitedArticlesApi.md#generateamicitedarticle) | **POST** /v2/amicited/articles/generate | Generate Amicited Article
*AmICitedArticlesApi* | [**getAmicitedArticle**](docs/AmICitedArticlesApi.md#getamicitedarticle) | **GET** /v2/amicited/articles/{article_id} | Get Amicited Article
*AmICitedArticlesApi* | [**listAmicitedArticlePrompts**](docs/AmICitedArticlesApi.md#listamicitedarticleprompts) | **GET** /v2/amicited/articles/{article_id}/prompts | List Amicited Article Prompts
*AmICitedArticlesApi* | [**listAmicitedArticles**](docs/AmICitedArticlesApi.md#listamicitedarticles) | **GET** /v2/amicited/articles | List Amicited Articles
*AmICitedArticlesApi* | [**retryAmicitedArticle**](docs/AmICitedArticlesApi.md#retryamicitedarticle) | **POST** /v2/amicited/articles/{article_id}/retry | Retry Amicited Article
*AmICitedArticlesApi* | [**setAmicitedArticlePublicShare**](docs/AmICitedArticlesApi.md#setamicitedarticlepublicshare) | **PATCH** /v2/amicited/articles/{article_id}/public-share | Set Amicited Article Public Share
*AmICitedArticlesApi* | [**updateAmicitedArticle**](docs/AmICitedArticlesApi.md#updateamicitedarticle) | **PATCH** /v2/amicited/articles/{article_id} | Update Amicited Article
*AmICitedBacklinksApi* | [**bulkBacklinkAction**](docs/AmICitedBacklinksApi.md#bulkbacklinkaction) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk-action | Bulk Backlink Action
*AmICitedBacklinksApi* | [**createBacklink**](docs/AmICitedBacklinksApi.md#createbacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink
*AmICitedBacklinksApi* | [**createBacklinksBulk**](docs/AmICitedBacklinksApi.md#createbacklinksbulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk
*AmICitedBacklinksApi* | [**deleteBacklink**](docs/AmICitedBacklinksApi.md#deletebacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink
*AmICitedBacklinksApi* | [**getBacklink**](docs/AmICitedBacklinksApi.md#getbacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink
*AmICitedBacklinksApi* | [**getBacklinkOrganicTimeseries**](docs/AmICitedBacklinksApi.md#getbacklinkorganictimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries
*AmICitedBacklinksApi* | [**getBacklinkOrganicTotals**](docs/AmICitedBacklinksApi.md#getbacklinkorganictotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals
*AmICitedBacklinksApi* | [**getBacklinkSourceMetrics**](docs/AmICitedBacklinksApi.md#getbacklinksourcemetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics
*AmICitedBacklinksApi* | [**getBacklinkStatistics**](docs/AmICitedBacklinksApi.md#getbacklinkstatistics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/statistics | Get Backlink Statistics
*AmICitedBacklinksApi* | [**getBacklinkStatusHistory**](docs/AmICitedBacklinksApi.md#getbacklinkstatushistory) | **GET** /v2/amicited/domains/{domain_id}/backlinks/status-history | Get Backlink Status History
*AmICitedBacklinksApi* | [**getBacklinkTraffic**](docs/AmICitedBacklinksApi.md#getbacklinktraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic
*AmICitedBacklinksApi* | [**getChecks**](docs/AmICitedBacklinksApi.md#getchecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks
*AmICitedBacklinksApi* | [**getDailyStatus**](docs/AmICitedBacklinksApi.md#getdailystatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status
*AmICitedBacklinksApi* | [**listBacklinkIds**](docs/AmICitedBacklinksApi.md#listbacklinkids) | **GET** /v2/amicited/domains/{domain_id}/backlinks/ids | List Backlink Ids
*AmICitedBacklinksApi* | [**listBacklinks**](docs/AmICitedBacklinksApi.md#listbacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks
*AmICitedBacklinksApi* | [**pauseBacklink**](docs/AmICitedBacklinksApi.md#pausebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink
*AmICitedBacklinksApi* | [**refreshBacklinkSourceMetrics**](docs/AmICitedBacklinksApi.md#refreshbacklinksourcemetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics
*AmICitedBacklinksApi* | [**requestCheck**](docs/AmICitedBacklinksApi.md#requestcheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check
*AmICitedBacklinksApi* | [**resumeBacklink**](docs/AmICitedBacklinksApi.md#resumebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink
*AmICitedBacklinksApi* | [**updateBacklink**](docs/AmICitedBacklinksApi.md#updatebacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink
*AmICitedBingPPCApi* | [**getBingPpcCampaigns**](docs/AmICitedBingPPCApi.md#getbingppccampaigns) | **GET** /v2/amicited/bing-ppc-platform/campaigns | Get Bing Ppc Campaigns
*AmICitedBingPPCApi* | [**getBingPpcCountries**](docs/AmICitedBingPPCApi.md#getbingppccountries) | **GET** /v2/amicited/bing-ppc-platform/countries | Get Bing Ppc Countries
*AmICitedBingPPCApi* | [**getBingPpcDevices**](docs/AmICitedBingPPCApi.md#getbingppcdevices) | **GET** /v2/amicited/bing-ppc-platform/devices | Get Bing Ppc Devices
*AmICitedBingPPCApi* | [**getBingPpcKeywordGraph**](docs/AmICitedBingPPCApi.md#getbingppckeywordgraph) | **GET** /v2/amicited/bing-ppc-platform/keyword-graph | Get Bing Ppc Keyword Graph
*AmICitedBingPPCApi* | [**getBingPpcKeywords**](docs/AmICitedBingPPCApi.md#getbingppckeywords) | **GET** /v2/amicited/bing-ppc-platform/keywords | Get Bing Ppc Keywords
*AmICitedBingPPCApi* | [**getBingPpcOverview**](docs/AmICitedBingPPCApi.md#getbingppcoverview) | **GET** /v2/amicited/bing-ppc-platform/overview | Get Bing Ppc Overview
*AmICitedBingPPCApi* | [**getBingPpcSearchTerms**](docs/AmICitedBingPPCApi.md#getbingppcsearchterms) | **GET** /v2/amicited/bing-ppc-platform/search-terms | Get Bing Ppc Search Terms
*AmICitedBingWebmasterToolsApi* | [**generateIndexnowKey**](docs/AmICitedBingWebmasterToolsApi.md#generateindexnowkey) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/generate-key | Generate Indexnow Key
*AmICitedBingWebmasterToolsApi* | [**getBingWmtCrawlIssues**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtcrawlissues) | **GET** /v2/amicited/bing-webmaster-platform/crawl/issues | Get Bing Wmt Crawl Issues
*AmICitedBingWebmasterToolsApi* | [**getBingWmtCrawlStats**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtcrawlstats) | **GET** /v2/amicited/bing-webmaster-platform/crawl/stats | Get Bing Wmt Crawl Stats
*AmICitedBingWebmasterToolsApi* | [**getBingWmtDirectories**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtdirectories) | **GET** /v2/amicited/bing-webmaster-platform/directories | Get Bing Wmt Directories
*AmICitedBingWebmasterToolsApi* | [**getBingWmtOverview**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtoverview) | **GET** /v2/amicited/bing-webmaster-platform/overview | Get Bing Wmt Overview
*AmICitedBingWebmasterToolsApi* | [**getBingWmtPages**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtpages) | **GET** /v2/amicited/bing-webmaster-platform/pages | Get Bing Wmt Pages
*AmICitedBingWebmasterToolsApi* | [**getBingWmtQueries**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmtqueries) | **GET** /v2/amicited/bing-webmaster-platform/queries | Get Bing Wmt Queries
*AmICitedBingWebmasterToolsApi* | [**getBingWmtUrlSubmissionQuota**](docs/AmICitedBingWebmasterToolsApi.md#getbingwmturlsubmissionquota) | **GET** /v2/amicited/bing-webmaster-platform/url-submission/quota | Get Bing Wmt Url Submission Quota
*AmICitedBingWebmasterToolsApi* | [**getIndexnowStatus**](docs/AmICitedBingWebmasterToolsApi.md#getindexnowstatus) | **GET** /v2/amicited/bing-webmaster-platform/indexnow/ | Get Indexnow Status
*AmICitedBingWebmasterToolsApi* | [**setIndexnowAutoSubmit**](docs/AmICitedBingWebmasterToolsApi.md#setindexnowautosubmit) | **PATCH** /v2/amicited/bing-webmaster-platform/indexnow/auto-submit | Set Indexnow Auto Submit
*AmICitedBingWebmasterToolsApi* | [**setIndexnowKey**](docs/AmICitedBingWebmasterToolsApi.md#setindexnowkey) | **PUT** /v2/amicited/bing-webmaster-platform/indexnow/key | Set Indexnow Key
*AmICitedBingWebmasterToolsApi* | [**submitBingWmtUrl**](docs/AmICitedBingWebmasterToolsApi.md#submitbingwmturl) | **POST** /v2/amicited/bing-webmaster-platform/url-submission | Submit Bing Wmt Url
*AmICitedBingWebmasterToolsApi* | [**submitBingWmtUrlBatch**](docs/AmICitedBingWebmasterToolsApi.md#submitbingwmturlbatch) | **POST** /v2/amicited/bing-webmaster-platform/url-submission/batch | Submit Bing Wmt Url Batch
*AmICitedBingWebmasterToolsApi* | [**submitIndexnowUrls**](docs/AmICitedBingWebmasterToolsApi.md#submitindexnowurls) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/submit | Submit Indexnow Urls
*AmICitedBingWebmasterToolsApi* | [**verifyIndexnowKeyFile**](docs/AmICitedBingWebmasterToolsApi.md#verifyindexnowkeyfile) | **POST** /v2/amicited/bing-webmaster-platform/indexnow/verify-key-file | Verify Indexnow Key File
*AmICitedBrandBookApi* | [**createBrandBookSection**](docs/AmICitedBrandBookApi.md#createbrandbooksection) | **POST** /v2/amicited/brand-book/sections | Create Brand Book Section
*AmICitedBrandBookApi* | [**deleteBrandBookSection**](docs/AmICitedBrandBookApi.md#deletebrandbooksection) | **DELETE** /v2/amicited/brand-book/sections/{section_id} | Delete Brand Book Section
*AmICitedBrandBookApi* | [**getBrandBook**](docs/AmICitedBrandBookApi.md#getbrandbook) | **GET** /v2/amicited/brand-book | Get Brand Book
*AmICitedBrandBookApi* | [**getBrandBookSection**](docs/AmICitedBrandBookApi.md#getbrandbooksection) | **GET** /v2/amicited/brand-book/sections/{section_id} | Get Brand Book Section
*AmICitedBrandBookApi* | [**getBrandBookSectionVersion**](docs/AmICitedBrandBookApi.md#getbrandbooksectionversion) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id} | Get Brand Book Section Version
*AmICitedBrandBookApi* | [**getBrandBookSkill**](docs/AmICitedBrandBookApi.md#getbrandbookskill) | **GET** /v2/amicited/brand-book/skill | Get Brand Book Skill
*AmICitedBrandBookApi* | [**listBrandBookSectionVersions**](docs/AmICitedBrandBookApi.md#listbrandbooksectionversions) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions | List Brand Book Section Versions
*AmICitedBrandBookApi* | [**restoreBrandBookSectionVersion**](docs/AmICitedBrandBookApi.md#restorebrandbooksectionversion) | **POST** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id}/restore | Restore Brand Book Section Version
*AmICitedBrandBookApi* | [**saveBrandBookSource**](docs/AmICitedBrandBookApi.md#savebrandbooksource) | **POST** /v2/amicited/brand-book/source | Save Brand Book Source
*AmICitedBrandBookApi* | [**updateBrandBookSection**](docs/AmICitedBrandBookApi.md#updatebrandbooksection) | **PATCH** /v2/amicited/brand-book/sections/{section_id} | Update Brand Book Section
*AmICitedCMSApi* | [**createCmsContent**](docs/AmICitedCMSApi.md#createcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content | Create Cms Content
*AmICitedCMSApi* | [**getCmsConnection**](docs/AmICitedCMSApi.md#getcmsconnection) | **GET** /v2/amicited/cms/domains/{domain_id}/connection | Get Cms Connection
*AmICitedCMSApi* | [**getCmsContent**](docs/AmICitedCMSApi.md#getcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/get | Get Cms Content
*AmICitedCMSApi* | [**listCmsContent**](docs/AmICitedCMSApi.md#listcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/search | List Cms Content
*AmICitedCMSApi* | [**listCmsPostTypes**](docs/AmICitedCMSApi.md#listcmsposttypes) | **GET** /v2/amicited/cms/domains/{domain_id}/post-types | List Cms Post Types
*AmICitedCMSApi* | [**listCmsTaxonomyTerms**](docs/AmICitedCMSApi.md#listcmstaxonomyterms) | **POST** /v2/amicited/cms/domains/{domain_id}/taxonomy-terms | List Cms Taxonomy Terms
*AmICitedCMSApi* | [**publishCmsContent**](docs/AmICitedCMSApi.md#publishcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/{external_id}/publish | Publish Cms Content
*AmICitedCMSApi* | [**setCmsSource**](docs/AmICitedCMSApi.md#setcmssource) | **PUT** /v2/amicited/cms/domains/{domain_id}/source | Set Cms Source
*AmICitedCampaignDiagnosticsApi* | [**getCampaignDiagnostics**](docs/AmICitedCampaignDiagnosticsApi.md#getcampaigndiagnostics) | **GET** /v2/amicited/campaign-diagnostics | Get Campaign Diagnostics
*AmICitedChatGPTAdsApi* | [**archiveChatgptAdsCustomAudience**](docs/AmICitedChatGPTAdsApi.md#archivechatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/archive | Archive Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**changeChatgptAdsCustomAudienceMembers**](docs/AmICitedChatGPTAdsApi.md#changechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/members | Change Chatgpt Ads Custom Audience Members
*AmICitedChatGPTAdsApi* | [**createChatgptAd**](docs/AmICitedChatGPTAdsApi.md#createchatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives | Create Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**createChatgptAdGroup**](docs/AmICitedChatGPTAdsApi.md#createchatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups | Create Chatgpt Ad Group
*AmICitedChatGPTAdsApi* | [**createChatgptAdsCampaign**](docs/AmICitedChatGPTAdsApi.md#createchatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns | Create Chatgpt Ads Campaign
*AmICitedChatGPTAdsApi* | [**createChatgptAdsConversionsApiKey**](docs/AmICitedChatGPTAdsApi.md#createchatgptadsconversionsapikey) | **POST** /v2/amicited/chatgpt-platform/conversions/api-keys | Create Chatgpt Ads Conversions Api Key
*AmICitedChatGPTAdsApi* | [**createChatgptAdsCustomAudience**](docs/AmICitedChatGPTAdsApi.md#createchatgptadscustomaudience) | **POST** /v2/amicited/chatgpt-platform/audiences | Create Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**createChatgptAdsEventSetting**](docs/AmICitedChatGPTAdsApi.md#createchatgptadseventsetting) | **POST** /v2/amicited/chatgpt-platform/conversions/event-settings | Create Chatgpt Ads Event Setting
*AmICitedChatGPTAdsApi* | [**createChatgptAdsPixel**](docs/AmICitedChatGPTAdsApi.md#createchatgptadspixel) | **POST** /v2/amicited/chatgpt-platform/conversions/pixels | Create Chatgpt Ads Pixel
*AmICitedChatGPTAdsApi* | [**getAdsSemanticMap**](docs/AmICitedChatGPTAdsApi.md#getadssemanticmap) | **GET** /v2/amicited/chatgpt-platform/semantic-map | Get Ads Semantic Map
*AmICitedChatGPTAdsApi* | [**getAdsSemanticMapStatus**](docs/AmICitedChatGPTAdsApi.md#getadssemanticmapstatus) | **GET** /v2/amicited/chatgpt-platform/semantic-map/status | Get Ads Semantic Map Status
*AmICitedChatGPTAdsApi* | [**getChatgptAdsBulkJob**](docs/AmICitedChatGPTAdsApi.md#getchatgptadsbulkjob) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id} | Get Chatgpt Ads Bulk Job
*AmICitedChatGPTAdsApi* | [**getChatgptAdsConnection**](docs/AmICitedChatGPTAdsApi.md#getchatgptadsconnection) | **GET** /v2/amicited/chatgpt-platform/connection | Get Chatgpt Ads Connection
*AmICitedChatGPTAdsApi* | [**getChatgptAdsCustomAudience**](docs/AmICitedChatGPTAdsApi.md#getchatgptadscustomaudience) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id} | Get Chatgpt Ads Custom Audience
*AmICitedChatGPTAdsApi* | [**getChatgptAdsCustomAudienceOperation**](docs/AmICitedChatGPTAdsApi.md#getchatgptadscustomaudienceoperation) | **GET** /v2/amicited/chatgpt-platform/audiences/{audience_id}/operations/{operation_id} | Get Chatgpt Ads Custom Audience Operation
*AmICitedChatGPTAdsApi* | [**getChatgptAdsEntity**](docs/AmICitedChatGPTAdsApi.md#getchatgptadsentity) | **GET** /v2/amicited/chatgpt-platform/{resource}/{resource_id} | Get Chatgpt Ads Entity
*AmICitedChatGPTAdsApi* | [**listChatgptAdGroups**](docs/AmICitedChatGPTAdsApi.md#listchatgptadgroups) | **GET** /v2/amicited/chatgpt-platform/ad-groups | List Chatgpt Ad Groups
*AmICitedChatGPTAdsApi* | [**listChatgptAds**](docs/AmICitedChatGPTAdsApi.md#listchatgptads) | **GET** /v2/amicited/chatgpt-platform/creatives | List Chatgpt Ads
*AmICitedChatGPTAdsApi* | [**listChatgptAdsBulkJobOperations**](docs/AmICitedChatGPTAdsApi.md#listchatgptadsbulkjoboperations) | **GET** /v2/amicited/chatgpt-platform/bulk-jobs/{job_id}/operations | List Chatgpt Ads Bulk Job Operations
*AmICitedChatGPTAdsApi* | [**listChatgptAdsCampaigns**](docs/AmICitedChatGPTAdsApi.md#listchatgptadscampaigns) | **GET** /v2/amicited/chatgpt-platform/campaigns | List Chatgpt Ads Campaigns
*AmICitedChatGPTAdsApi* | [**listChatgptAdsCustomAudiences**](docs/AmICitedChatGPTAdsApi.md#listchatgptadscustomaudiences) | **GET** /v2/amicited/chatgpt-platform/audiences | List Chatgpt Ads Custom Audiences
*AmICitedChatGPTAdsApi* | [**listChatgptAdsEventSettings**](docs/AmICitedChatGPTAdsApi.md#listchatgptadseventsettings) | **GET** /v2/amicited/chatgpt-platform/conversions/event-settings | List Chatgpt Ads Event Settings
*AmICitedChatGPTAdsApi* | [**listChatgptAdsRecentPixelEvents**](docs/AmICitedChatGPTAdsApi.md#listchatgptadsrecentpixelevents) | **GET** /v2/amicited/chatgpt-platform/conversions/events | List Chatgpt Ads Recent Pixel Events
*AmICitedChatGPTAdsApi* | [**mergeChatgptAdsCustomAudiences**](docs/AmICitedChatGPTAdsApi.md#mergechatgptadscustomaudiences) | **POST** /v2/amicited/chatgpt-platform/audiences/merge | Merge Chatgpt Ads Custom Audiences
*AmICitedChatGPTAdsApi* | [**previewChatgptAd**](docs/AmICitedChatGPTAdsApi.md#previewchatgptad) | **POST** /v2/amicited/chatgpt-platform/ads/{ad_id}/preview | Preview Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**queryChatgptAdsConversionInsights**](docs/AmICitedChatGPTAdsApi.md#querychatgptadsconversioninsights) | **POST** /v2/amicited/chatgpt-platform/insights/conversions | Query Chatgpt Ads Conversion Insights
*AmICitedChatGPTAdsApi* | [**queryChatgptAdsInsights**](docs/AmICitedChatGPTAdsApi.md#querychatgptadsinsights) | **POST** /v2/amicited/chatgpt-platform/insights | Query Chatgpt Ads Insights
*AmICitedChatGPTAdsApi* | [**regenerateAdsSemanticMap**](docs/AmICitedChatGPTAdsApi.md#regenerateadssemanticmap) | **POST** /v2/amicited/chatgpt-platform/semantic-map/regenerate | Regenerate Ads Semantic Map
*AmICitedChatGPTAdsApi* | [**replaceChatgptAdsCustomAudienceMembers**](docs/AmICitedChatGPTAdsApi.md#replacechatgptadscustomaudiencemembers) | **POST** /v2/amicited/chatgpt-platform/audiences/{audience_id}/replace | Replace Chatgpt Ads Custom Audience Members
*AmICitedChatGPTAdsApi* | [**searchChatgptAdsLocations**](docs/AmICitedChatGPTAdsApi.md#searchchatgptadslocations) | **GET** /v2/amicited/chatgpt-platform/locations | Search Chatgpt Ads Locations
*AmICitedChatGPTAdsApi* | [**sendChatgptAdsConversionEvents**](docs/AmICitedChatGPTAdsApi.md#sendchatgptadsconversionevents) | **POST** /v2/amicited/chatgpt-platform/conversions/events | Send Chatgpt Ads Conversion Events
*AmICitedChatGPTAdsApi* | [**setChatgptAdsEntityStatus**](docs/AmICitedChatGPTAdsApi.md#setchatgptadsentitystatus) | **POST** /v2/amicited/chatgpt-platform/{resource}/{resource_id}/status | Set Chatgpt Ads Entity Status
*AmICitedChatGPTAdsApi* | [**submitChatgptAdsBulkJob**](docs/AmICitedChatGPTAdsApi.md#submitchatgptadsbulkjob) | **POST** /v2/amicited/chatgpt-platform/bulk-jobs | Submit Chatgpt Ads Bulk Job
*AmICitedChatGPTAdsApi* | [**suggestChatgptAdGroupHints**](docs/AmICitedChatGPTAdsApi.md#suggestchatgptadgrouphints) | **GET** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/hint-suggestions | Suggest Chatgpt Ad Group Hints
*AmICitedChatGPTAdsApi* | [**updateChatgptAd**](docs/AmICitedChatGPTAdsApi.md#updatechatgptad) | **POST** /v2/amicited/chatgpt-platform/creatives/{ad_id} | Update Chatgpt Ad
*AmICitedChatGPTAdsApi* | [**updateChatgptAdGroup**](docs/AmICitedChatGPTAdsApi.md#updatechatgptadgroup) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id} | Update Chatgpt Ad Group
*AmICitedChatGPTAdsApi* | [**updateChatgptAdGroupContextHints**](docs/AmICitedChatGPTAdsApi.md#updatechatgptadgroupcontexthints) | **POST** /v2/amicited/chatgpt-platform/ad-groups/{ad_group_id}/context-hints | Update Chatgpt Ad Group Context Hints
*AmICitedChatGPTAdsApi* | [**updateChatgptAdsCampaign**](docs/AmICitedChatGPTAdsApi.md#updatechatgptadscampaign) | **POST** /v2/amicited/chatgpt-platform/campaigns/{campaign_id} | Update Chatgpt Ads Campaign
*AmICitedChatGPTAdsApi* | [**updateChatgptAdsFeedProducts**](docs/AmICitedChatGPTAdsApi.md#updatechatgptadsfeedproducts) | **PATCH** /v2/amicited/chatgpt-platform/feeds/{feed_id}/products | Update Chatgpt Ads Feed Products
*AmICitedChatGPTAdsApi* | [**uploadChatgptAdsCreative**](docs/AmICitedChatGPTAdsApi.md#uploadchatgptadscreative) | **POST** /v2/amicited/chatgpt-platform/uploads | Upload Chatgpt Ads Creative
*AmICitedChatGPTAdsApi* | [**uploadChatgptAdsCustomAudienceFile**](docs/AmICitedChatGPTAdsApi.md#uploadchatgptadscustomaudiencefile) | **POST** /v2/amicited/chatgpt-platform/audiences/upload | Upload Chatgpt Ads Custom Audience File
*AmICitedCompetitorsApi* | [**bulkCreateAmicitedCompetitors**](docs/AmICitedCompetitorsApi.md#bulkcreateamicitedcompetitors) | **POST** /v2/amicited/competitors/bulk | Bulk Create Amicited Competitors
*AmICitedCompetitorsApi* | [**createAmicitedBrandOverride**](docs/AmICitedCompetitorsApi.md#createamicitedbrandoverride) | **POST** /v2/amicited/domains/{domain_id}/brand-overrides | Create Amicited Brand Override
*AmICitedCompetitorsApi* | [**createAmicitedCompetitor**](docs/AmICitedCompetitorsApi.md#createamicitedcompetitor) | **POST** /v2/amicited/competitors/create | Create Amicited Competitor
*AmICitedCompetitorsApi* | [**deleteAmicitedBrandOverride**](docs/AmICitedCompetitorsApi.md#deleteamicitedbrandoverride) | **DELETE** /v2/amicited/domains/{domain_id}/brand-overrides/{override_id} | Delete Amicited Brand Override
*AmICitedCompetitorsApi* | [**deleteAmicitedCompetitor**](docs/AmICitedCompetitorsApi.md#deleteamicitedcompetitor) | **DELETE** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Delete Amicited Competitor
*AmICitedCompetitorsApi* | [**listAmicitedBrandOverrides**](docs/AmICitedCompetitorsApi.md#listamicitedbrandoverrides) | **GET** /v2/amicited/domains/{domain_id}/brand-overrides | List Amicited Brand Overrides
*AmICitedCompetitorsApi* | [**listAmicitedCompetitorCandidates**](docs/AmICitedCompetitorsApi.md#listamicitedcompetitorcandidates) | **GET** /v2/amicited/competitors/candidates | List Amicited Competitor Candidates
*AmICitedCompetitorsApi* | [**listAmicitedCompetitors**](docs/AmICitedCompetitorsApi.md#listamicitedcompetitors) | **GET** /v2/amicited/competitors | List Amicited Competitors
*AmICitedCompetitorsApi* | [**updateAmicitedCompetitor**](docs/AmICitedCompetitorsApi.md#updateamicitedcompetitor) | **PUT** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Update Amicited Competitor
*AmICitedContentScoresApi* | [**exportContentScore**](docs/AmICitedContentScoresApi.md#exportcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/export | Export Content Score
*AmICitedContentScoresApi* | [**getContentScore**](docs/AmICitedContentScoresApi.md#getcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id} | Get Content Score
*AmICitedContentScoresApi* | [**getContentScoreSignals**](docs/AmICitedContentScoresApi.md#getcontentscoresignals) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/signals | Get Content Score Signals
*AmICitedContentScoresApi* | [**listContentScores**](docs/AmICitedContentScoresApi.md#listcontentscores) | **GET** /v2/amicited/domains/{domain_id}/content-scores | List Content Scores
*AmICitedContentScoresApi* | [**requestContentScore**](docs/AmICitedContentScoresApi.md#requestcontentscore) | **POST** /v2/amicited/domains/{domain_id}/content-scores | Request Content Score
*AmICitedCrUXApi* | [**getDashboardSummary**](docs/AmICitedCrUXApi.md#getdashboardsummary) | **GET** /v2/amicited/crux/dashboard-summary | Get Dashboard Summary
*AmICitedCrUXApi* | [**getDomainHistory**](docs/AmICitedCrUXApi.md#getdomainhistory) | **GET** /v2/amicited/crux/domains/{domain_id}/history | Get Domain History
*AmICitedCrUXApi* | [**getDomainImportStatus**](docs/AmICitedCrUXApi.md#getdomainimportstatus) | **GET** /v2/amicited/crux/domains/{domain_id}/import-status | Get Domain Import Status
*AmICitedCrUXApi* | [**getDomainPerformanceImpact**](docs/AmICitedCrUXApi.md#getdomainperformanceimpact) | **GET** /v2/amicited/crux/domains/{domain_id}/performance-impact | Get Domain Performance Impact
*AmICitedCrUXApi* | [**getPromptPerformanceImpact**](docs/AmICitedCrUXApi.md#getpromptperformanceimpact) | **GET** /v2/amicited/crux/prompts/{prompt_id}/performance-impact | Get Prompt Performance Impact
*AmICitedCrUXApi* | [**getUrlWebVitals**](docs/AmICitedCrUXApi.md#geturlwebvitals) | **GET** /v2/amicited/crux/domains/{domain_id}/url-web-vitals | Get Url Web Vitals
*AmICitedCrUXApi* | [**triggerDomainImport**](docs/AmICitedCrUXApi.md#triggerdomainimport) | **POST** /v2/amicited/crux/domains/{domain_id}/import | Trigger Domain Import
*AmICitedDashboardUsageApi* | [**reportDashboardUsage**](docs/AmICitedDashboardUsageApi.md#reportdashboardusage) | **POST** /v2/amicited/dashboard/usage | Report Dashboard Usage
*AmICitedDataChatApi* | [**cancelAmicitedDataChat**](docs/AmICitedDataChatApi.md#cancelamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/cancel | Cancel Amicited Data Chat
*AmICitedDataChatApi* | [**listAmicitedDataChatSessions**](docs/AmICitedDataChatApi.md#listamiciteddatachatsessions) | **GET** /v2/amicited/data-chat/sessions | List Amicited Data Chat Sessions
*AmICitedDataChatApi* | [**pollAmicitedDataChat**](docs/AmICitedDataChatApi.md#pollamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/events/{from_timestamp} | Poll Amicited Data Chat
*AmICitedDataChatApi* | [**startAmicitedDataChat**](docs/AmICitedDataChatApi.md#startamiciteddatachat) | **POST** /v2/amicited/data-chat | Start Amicited Data Chat
*AmICitedDecayApi* | [**getDecayAttribution**](docs/AmICitedDecayApi.md#getdecayattribution) | **GET** /v2/amicited/decay/attribution | Get Decay Attribution
*AmICitedDesktopApi* | [**reportDesktopUsage**](docs/AmICitedDesktopApi.md#reportdesktopusage) | **POST** /v2/amicited/desktop/usage | Report Desktop Usage
*AmICitedDirectoriesApi* | [**getDirectoryTree**](docs/AmICitedDirectoriesApi.md#getdirectorytree) | **GET** /v2/amicited/directories | Get Directory Tree
*AmICitedDomainsApi* | [**createAmicitedDomain**](docs/AmICitedDomainsApi.md#createamiciteddomain) | **POST** /v2/amicited/domains | Create Amicited Domain
*AmICitedDomainsApi* | [**deleteAmicitedDomain**](docs/AmICitedDomainsApi.md#deleteamiciteddomain) | **DELETE** /v2/amicited/domains/{domain_id} | Delete Amicited Domain
*AmICitedDomainsApi* | [**getAmicitedDomain**](docs/AmICitedDomainsApi.md#getamiciteddomain) | **GET** /v2/amicited/domains/{domain_id} | Get Amicited Domain
*AmICitedDomainsApi* | [**listAmicitedDomains**](docs/AmICitedDomainsApi.md#listamiciteddomains) | **GET** /v2/amicited/domains | List Amicited Domains
*AmICitedDomainsApi* | [**reactivateAmicitedDomain**](docs/AmICitedDomainsApi.md#reactivateamiciteddomain) | **POST** /v2/amicited/domains/{domain_id}/reactivate | Reactivate Amicited Domain
*AmICitedDomainsApi* | [**updateAmicitedDomain**](docs/AmICitedDomainsApi.md#updateamiciteddomain) | **PUT** /v2/amicited/domains/{domain_id} | Update Amicited Domain
*AmICitedEshopDiagnosticsApi* | [**getEshopDataHealth**](docs/AmICitedEshopDiagnosticsApi.md#geteshopdatahealth) | **GET** /v2/amicited/eshop-diagnostics/data-health | Get Eshop Data Health
*AmICitedEshopDiagnosticsApi* | [**recheckEshopDataHealth**](docs/AmICitedEshopDiagnosticsApi.md#recheckeshopdatahealth) | **POST** /v2/amicited/eshop-diagnostics/data-health/recheck | Recheck Eshop Data Health
*AmICitedEshopReportsApi* | [**createEshopSegmentDefinition**](docs/AmICitedEshopReportsApi.md#createeshopsegmentdefinition) | **POST** /v2/amicited/eshop-reports/segments/definitions | Create Eshop Segment Definition
*AmICitedEshopReportsApi* | [**deleteEshopSegmentDefinition**](docs/AmICitedEshopReportsApi.md#deleteeshopsegmentdefinition) | **DELETE** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Delete Eshop Segment Definition
*AmICitedEshopReportsApi* | [**exportEshopSegmentCustomers**](docs/AmICitedEshopReportsApi.md#exporteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers/export | Export Eshop Segment Customers
*AmICitedEshopReportsApi* | [**getEshopAssortment**](docs/AmICitedEshopReportsApi.md#geteshopassortment) | **GET** /v2/amicited/eshop-reports/assortment | Get Eshop Assortment
*AmICitedEshopReportsApi* | [**getEshopCacRoas**](docs/AmICitedEshopReportsApi.md#geteshopcacroas) | **GET** /v2/amicited/eshop-reports/cac-roas | Get Eshop Cac Roas
*AmICitedEshopReportsApi* | [**getEshopCalendar**](docs/AmICitedEshopReportsApi.md#geteshopcalendar) | **GET** /v2/amicited/eshop-reports/calendar | Get Eshop Calendar
*AmICitedEshopReportsApi* | [**getEshopCockpit**](docs/AmICitedEshopReportsApi.md#geteshopcockpit) | **GET** /v2/amicited/eshop-reports/cockpit | Get Eshop Cockpit
*AmICitedEshopReportsApi* | [**getEshopCostMix**](docs/AmICitedEshopReportsApi.md#geteshopcostmix) | **GET** /v2/amicited/eshop-reports/cost-mix | Get Eshop Cost Mix
*AmICitedEshopReportsApi* | [**getEshopCrossSource**](docs/AmICitedEshopReportsApi.md#geteshopcrosssource) | **GET** /v2/amicited/eshop-reports/cross-source | Get Eshop Cross Source
*AmICitedEshopReportsApi* | [**getEshopCustomerDetail**](docs/AmICitedEshopReportsApi.md#geteshopcustomerdetail) | **GET** /v2/amicited/eshop-reports/customer-detail | Get Eshop Customer Detail
*AmICitedEshopReportsApi* | [**getEshopEntryProduct**](docs/AmICitedEshopReportsApi.md#geteshopentryproduct) | **GET** /v2/amicited/eshop-reports/entry-products | Get Eshop Entry Product
*AmICitedEshopReportsApi* | [**getEshopGeoProfitability**](docs/AmICitedEshopReportsApi.md#geteshopgeoprofitability) | **GET** /v2/amicited/eshop-reports/geo-profitability | Get Eshop Geo Profitability
*AmICitedEshopReportsApi* | [**getEshopGeography**](docs/AmICitedEshopReportsApi.md#geteshopgeography) | **GET** /v2/amicited/eshop-reports/geography | Get Eshop Geography
*AmICitedEshopReportsApi* | [**getEshopKpiDeck**](docs/AmICitedEshopReportsApi.md#geteshopkpideck) | **GET** /v2/amicited/eshop-reports/kpis | Get Eshop Kpi Deck
*AmICitedEshopReportsApi* | [**getEshopLedger**](docs/AmICitedEshopReportsApi.md#geteshopledger) | **GET** /v2/amicited/eshop-reports/ledger | Get Eshop Ledger
*AmICitedEshopReportsApi* | [**getEshopLtv**](docs/AmICitedEshopReportsApi.md#geteshopltv) | **GET** /v2/amicited/eshop-reports/ltv | Get Eshop Ltv
*AmICitedEshopReportsApi* | [**getEshopMarketingAds**](docs/AmICitedEshopReportsApi.md#geteshopmarketingads) | **GET** /v2/amicited/eshop-reports/marketing-ads | Get Eshop Marketing Ads
*AmICitedEshopReportsApi* | [**getEshopMaturation**](docs/AmICitedEshopReportsApi.md#geteshopmaturation) | **GET** /v2/amicited/eshop-reports/maturation | Get Eshop Maturation
*AmICitedEshopReportsApi* | [**getEshopMetrics**](docs/AmICitedEshopReportsApi.md#geteshopmetrics) | **GET** /v2/amicited/eshop-reports/metrics | Get Eshop Metrics
*AmICitedEshopReportsApi* | [**getEshopOperations**](docs/AmICitedEshopReportsApi.md#geteshopoperations) | **GET** /v2/amicited/eshop-reports/operations | Get Eshop Operations
*AmICitedEshopReportsApi* | [**getEshopOrderMix**](docs/AmICitedEshopReportsApi.md#geteshopordermix) | **GET** /v2/amicited/eshop-reports/order-mix | Get Eshop Order Mix
*AmICitedEshopReportsApi* | [**getEshopOverview**](docs/AmICitedEshopReportsApi.md#geteshopoverview) | **GET** /v2/amicited/eshop-reports/overview | Get Eshop Overview
*AmICitedEshopReportsApi* | [**getEshopPageEconomics**](docs/AmICitedEshopReportsApi.md#geteshoppageeconomics) | **GET** /v2/amicited/eshop-reports/page-economics | Get Eshop Page Economics
*AmICitedEshopReportsApi* | [**getEshopPreviews**](docs/AmICitedEshopReportsApi.md#geteshoppreviews) | **GET** /v2/amicited/eshop-reports/previews | Get Eshop Previews
*AmICitedEshopReportsApi* | [**getEshopProductAffinity**](docs/AmICitedEshopReportsApi.md#geteshopproductaffinity) | **GET** /v2/amicited/eshop-reports/product-affinity | Get Eshop Product Affinity
*AmICitedEshopReportsApi* | [**getEshopProductBundles**](docs/AmICitedEshopReportsApi.md#geteshopproductbundles) | **GET** /v2/amicited/eshop-reports/product-bundles | Get Eshop Product Bundles
*AmICitedEshopReportsApi* | [**getEshopProductDetail**](docs/AmICitedEshopReportsApi.md#geteshopproductdetail) | **GET** /v2/amicited/eshop-reports/product-detail | Get Eshop Product Detail
*AmICitedEshopReportsApi* | [**getEshopProductPriceSeries**](docs/AmICitedEshopReportsApi.md#geteshopproductpriceseries) | **GET** /v2/amicited/eshop-reports/products/price-series | Get Eshop Product Price Series
*AmICitedEshopReportsApi* | [**getEshopProducts**](docs/AmICitedEshopReportsApi.md#geteshopproducts) | **GET** /v2/amicited/eshop-reports/products | Get Eshop Products
*AmICitedEshopReportsApi* | [**getEshopReconciliation**](docs/AmICitedEshopReportsApi.md#geteshopreconciliation) | **GET** /v2/amicited/eshop-reports/reconciliation | Get Eshop Reconciliation
*AmICitedEshopReportsApi* | [**getEshopRepeat**](docs/AmICitedEshopReportsApi.md#geteshoprepeat) | **GET** /v2/amicited/eshop-reports/repeat | Get Eshop Repeat
*AmICitedEshopReportsApi* | [**getEshopReplenishment**](docs/AmICitedEshopReportsApi.md#geteshopreplenishment) | **GET** /v2/amicited/eshop-reports/segments/replenishment | Get Eshop Replenishment
*AmICitedEshopReportsApi* | [**getEshopRetention**](docs/AmICitedEshopReportsApi.md#geteshopretention) | **GET** /v2/amicited/eshop-reports/retention | Get Eshop Retention
*AmICitedEshopReportsApi* | [**getEshopSegmentCustomers**](docs/AmICitedEshopReportsApi.md#geteshopsegmentcustomers) | **GET** /v2/amicited/eshop-reports/segment-customers | Get Eshop Segment Customers
*AmICitedEshopReportsApi* | [**getEshopSegmentDefinitionCustomers**](docs/AmICitedEshopReportsApi.md#geteshopsegmentdefinitioncustomers) | **GET** /v2/amicited/eshop-reports/segments/definitions/{definition_id}/customers | Get Eshop Segment Definition Customers
*AmICitedEshopReportsApi* | [**getEshopSegmentTransitions**](docs/AmICitedEshopReportsApi.md#geteshopsegmenttransitions) | **GET** /v2/amicited/eshop-reports/segments/transitions | Get Eshop Segment Transitions
*AmICitedEshopReportsApi* | [**getEshopSegments**](docs/AmICitedEshopReportsApi.md#geteshopsegments) | **GET** /v2/amicited/eshop-reports/segments | Get Eshop Segments
*AmICitedEshopReportsApi* | [**getEshopSegmentsMatrix**](docs/AmICitedEshopReportsApi.md#geteshopsegmentsmatrix) | **GET** /v2/amicited/eshop-reports/segments/matrix | Get Eshop Segments Matrix
*AmICitedEshopReportsApi* | [**getEshopSeries**](docs/AmICitedEshopReportsApi.md#geteshopseries) | **GET** /v2/amicited/eshop-reports/series | Get Eshop Series
*AmICitedEshopReportsApi* | [**getEshopWeather**](docs/AmICitedEshopReportsApi.md#geteshopweather) | **GET** /v2/amicited/eshop-reports/weather | Get Eshop Weather
*AmICitedEshopReportsApi* | [**listEshopSegmentDefinitions**](docs/AmICitedEshopReportsApi.md#listeshopsegmentdefinitions) | **GET** /v2/amicited/eshop-reports/segments/definitions | List Eshop Segment Definitions
*AmICitedEshopReportsApi* | [**updateEshopSegmentDefinition**](docs/AmICitedEshopReportsApi.md#updateeshopsegmentdefinition) | **PATCH** /v2/amicited/eshop-reports/segments/definitions/{definition_id} | Update Eshop Segment Definition
*AmICitedEshopSettingsApi* | [**clearMarketingChannelDays**](docs/AmICitedEshopSettingsApi.md#clearmarketingchanneldays) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | Clear Marketing Channel Days
*AmICitedEshopSettingsApi* | [**deleteEshopCostInputs**](docs/AmICitedEshopSettingsApi.md#deleteeshopcostinputs) | **DELETE** /v2/amicited/eshop-settings/cost-inputs/{effective_from} | Delete Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**deleteEshopCustomCost**](docs/AmICitedEshopSettingsApi.md#deleteeshopcustomcost) | **DELETE** /v2/amicited/eshop-settings/custom-costs/{cost_id} | Delete Eshop Custom Cost
*AmICitedEshopSettingsApi* | [**deleteEshopProductCost**](docs/AmICitedEshopSettingsApi.md#deleteeshopproductcost) | **DELETE** /v2/amicited/eshop-settings/product-costs/{effective_from} | Delete Eshop Product Cost
*AmICitedEshopSettingsApi* | [**deleteEshopProfitPlan**](docs/AmICitedEshopSettingsApi.md#deleteeshopprofitplan) | **DELETE** /v2/amicited/eshop-settings/profit-plans/{period_start} | Delete Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**deleteMarketingChannel**](docs/AmICitedEshopSettingsApi.md#deletemarketingchannel) | **DELETE** /v2/amicited/eshop-settings/marketing-channels/{channel_id} | Delete Marketing Channel
*AmICitedEshopSettingsApi* | [**exportEshopCustomCosts**](docs/AmICitedEshopSettingsApi.md#exporteshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs/export | Export Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**exportEshopProductCosts**](docs/AmICitedEshopSettingsApi.md#exporteshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs/export | Export Eshop Product Costs
*AmICitedEshopSettingsApi* | [**exportMarketingChannelDays**](docs/AmICitedEshopSettingsApi.md#exportmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/export | Export Marketing Channel Days
*AmICitedEshopSettingsApi* | [**getCurrentEshopProfitPlan**](docs/AmICitedEshopSettingsApi.md#getcurrenteshopprofitplan) | **GET** /v2/amicited/eshop-settings/profit-plans/current | Get Current Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**getEshopSettings**](docs/AmICitedEshopSettingsApi.md#geteshopsettings) | **GET** /v2/amicited/eshop-settings | Get Eshop Settings
*AmICitedEshopSettingsApi* | [**importEshopCustomCosts**](docs/AmICitedEshopSettingsApi.md#importeshopcustomcosts) | **POST** /v2/amicited/eshop-settings/custom-costs/import | Import Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**importEshopProductCosts**](docs/AmICitedEshopSettingsApi.md#importeshopproductcosts) | **POST** /v2/amicited/eshop-settings/product-costs/import | Import Eshop Product Costs
*AmICitedEshopSettingsApi* | [**importMarketingChannelDays**](docs/AmICitedEshopSettingsApi.md#importmarketingchanneldays) | **POST** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days/import | Import Marketing Channel Days
*AmICitedEshopSettingsApi* | [**importMarketingChannels**](docs/AmICitedEshopSettingsApi.md#importmarketingchannels) | **POST** /v2/amicited/eshop-settings/marketing-channels/import | Import Marketing Channels
*AmICitedEshopSettingsApi* | [**listEshopCostInputs**](docs/AmICitedEshopSettingsApi.md#listeshopcostinputs) | **GET** /v2/amicited/eshop-settings/cost-inputs | List Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**listEshopCostsInForce**](docs/AmICitedEshopSettingsApi.md#listeshopcostsinforce) | **GET** /v2/amicited/eshop-settings/product-costs/current | List Eshop Costs In Force
*AmICitedEshopSettingsApi* | [**listEshopCostsOverlapping**](docs/AmICitedEshopSettingsApi.md#listeshopcostsoverlapping) | **GET** /v2/amicited/eshop-settings/product-costs/history | List Eshop Costs Overlapping
*AmICitedEshopSettingsApi* | [**listEshopCurrencies**](docs/AmICitedEshopSettingsApi.md#listeshopcurrencies) | **GET** /v2/amicited/eshop-settings/currencies | List Eshop Currencies
*AmICitedEshopSettingsApi* | [**listEshopCustomCosts**](docs/AmICitedEshopSettingsApi.md#listeshopcustomcosts) | **GET** /v2/amicited/eshop-settings/custom-costs | List Eshop Custom Costs
*AmICitedEshopSettingsApi* | [**listEshopPaymentMap**](docs/AmICitedEshopSettingsApi.md#listeshoppaymentmap) | **GET** /v2/amicited/eshop-settings/payment-map | List Eshop Payment Map
*AmICitedEshopSettingsApi* | [**listEshopProductCosts**](docs/AmICitedEshopSettingsApi.md#listeshopproductcosts) | **GET** /v2/amicited/eshop-settings/product-costs | List Eshop Product Costs
*AmICitedEshopSettingsApi* | [**listEshopProfitPlans**](docs/AmICitedEshopSettingsApi.md#listeshopprofitplans) | **GET** /v2/amicited/eshop-settings/profit-plans | List Eshop Profit Plans
*AmICitedEshopSettingsApi* | [**listEshopStatusMap**](docs/AmICitedEshopSettingsApi.md#listeshopstatusmap) | **GET** /v2/amicited/eshop-settings/status-map | List Eshop Status Map
*AmICitedEshopSettingsApi* | [**listMarketingChannelDays**](docs/AmICitedEshopSettingsApi.md#listmarketingchanneldays) | **GET** /v2/amicited/eshop-settings/marketing-channels/{channel_id}/days | List Marketing Channel Days
*AmICitedEshopSettingsApi* | [**listMarketingChannels**](docs/AmICitedEshopSettingsApi.md#listmarketingchannels) | **GET** /v2/amicited/eshop-settings/marketing-channels | List Marketing Channels
*AmICitedEshopSettingsApi* | [**setEshopCustomerIdentity**](docs/AmICitedEshopSettingsApi.md#seteshopcustomeridentity) | **PUT** /v2/amicited/eshop-settings/customer-identity | Set Eshop Customer Identity
*AmICitedEshopSettingsApi* | [**setEshopProductCost**](docs/AmICitedEshopSettingsApi.md#seteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs/current | Set Eshop Product Cost
*AmICitedEshopSettingsApi* | [**setEshopProductCosts**](docs/AmICitedEshopSettingsApi.md#seteshopproductcosts) | **PUT** /v2/amicited/eshop-settings/product-costs/current/batch | Set Eshop Product Costs
*AmICitedEshopSettingsApi* | [**updateEshopSettings**](docs/AmICitedEshopSettingsApi.md#updateeshopsettings) | **PUT** /v2/amicited/eshop-settings | Update Eshop Settings
*AmICitedEshopSettingsApi* | [**upsertEshopCostInputs**](docs/AmICitedEshopSettingsApi.md#upserteshopcostinputs) | **PUT** /v2/amicited/eshop-settings/cost-inputs | Upsert Eshop Cost Inputs
*AmICitedEshopSettingsApi* | [**upsertEshopCustomCost**](docs/AmICitedEshopSettingsApi.md#upserteshopcustomcost) | **PUT** /v2/amicited/eshop-settings/custom-costs | Upsert Eshop Custom Cost
*AmICitedEshopSettingsApi* | [**upsertEshopPaymentMap**](docs/AmICitedEshopSettingsApi.md#upserteshoppaymentmap) | **PUT** /v2/amicited/eshop-settings/payment-map | Upsert Eshop Payment Map
*AmICitedEshopSettingsApi* | [**upsertEshopProductCost**](docs/AmICitedEshopSettingsApi.md#upserteshopproductcost) | **PUT** /v2/amicited/eshop-settings/product-costs | Upsert Eshop Product Cost
*AmICitedEshopSettingsApi* | [**upsertEshopProfitPlan**](docs/AmICitedEshopSettingsApi.md#upserteshopprofitplan) | **PUT** /v2/amicited/eshop-settings/profit-plans | Upsert Eshop Profit Plan
*AmICitedEshopSettingsApi* | [**upsertEshopStatusMap**](docs/AmICitedEshopSettingsApi.md#upserteshopstatusmap) | **PUT** /v2/amicited/eshop-settings/status-map | Upsert Eshop Status Map
*AmICitedEshopSettingsApi* | [**upsertMarketingChannel**](docs/AmICitedEshopSettingsApi.md#upsertmarketingchannel) | **PUT** /v2/amicited/eshop-settings/marketing-channels | Upsert Marketing Channel
*AmICitedFreeToolsApi* | [**getAmicitedBrandVisibilityRun**](docs/AmICitedFreeToolsApi.md#getamicitedbrandvisibilityrun) | **GET** /v2/amicited/free-tools/brand-visibility/runs/{run_id} | Get Amicited Brand Visibility Run
*AmICitedFreeToolsApi* | [**getAmicitedLlmsTxtRun**](docs/AmICitedFreeToolsApi.md#getamicitedllmstxtrun) | **GET** /v2/amicited/free-tools/llms-txt/runs/{run_id} | Get Amicited Llms Txt Run
*AmICitedFreeToolsApi* | [**getAmicitedQueryFanoutRun**](docs/AmICitedFreeToolsApi.md#getamicitedqueryfanoutrun) | **GET** /v2/amicited/free-tools/query-fanout/runs/{run_id} | Get Amicited Query Fanout Run
*AmICitedFreeToolsApi* | [**getAmicitedSiteHealthRun**](docs/AmICitedFreeToolsApi.md#getamicitedsitehealthrun) | **GET** /v2/amicited/free-tools/site-health/runs/{run_id} | Get Amicited Site Health Run
*AmICitedFreeToolsApi* | [**getAmicitedWatermarkDetectionRun**](docs/AmICitedFreeToolsApi.md#getamicitedwatermarkdetectionrun) | **GET** /v2/amicited/free-tools/watermark-detection/runs/{run_id} | Get Amicited Watermark Detection Run
*AmICitedFreeToolsApi* | [**getAmicitedWatermarkRemovalRun**](docs/AmICitedFreeToolsApi.md#getamicitedwatermarkremovalrun) | **GET** /v2/amicited/free-tools/watermark-removal/runs/{run_id} | Get Amicited Watermark Removal Run
*AmICitedFreeToolsApi* | [**startAmicitedBrandVisibilityRun**](docs/AmICitedFreeToolsApi.md#startamicitedbrandvisibilityrun) | **POST** /v2/amicited/free-tools/brand-visibility/runs | Start Amicited Brand Visibility Run
*AmICitedFreeToolsApi* | [**startAmicitedLlmsTxtRun**](docs/AmICitedFreeToolsApi.md#startamicitedllmstxtrun) | **POST** /v2/amicited/free-tools/llms-txt/runs | Start Amicited Llms Txt Run
*AmICitedFreeToolsApi* | [**startAmicitedQueryFanoutRun**](docs/AmICitedFreeToolsApi.md#startamicitedqueryfanoutrun) | **POST** /v2/amicited/free-tools/query-fanout/runs | Start Amicited Query Fanout Run
*AmICitedFreeToolsApi* | [**startAmicitedSiteHealthRun**](docs/AmICitedFreeToolsApi.md#startamicitedsitehealthrun) | **POST** /v2/amicited/free-tools/site-health/runs | Start Amicited Site Health Run
*AmICitedFreeToolsApi* | [**startAmicitedWatermarkDetectionRun**](docs/AmICitedFreeToolsApi.md#startamicitedwatermarkdetectionrun) | **POST** /v2/amicited/free-tools/watermark-detection/runs | Start Amicited Watermark Detection Run
*AmICitedFreeToolsApi* | [**startAmicitedWatermarkRemovalRun**](docs/AmICitedFreeToolsApi.md#startamicitedwatermarkremovalrun) | **POST** /v2/amicited/free-tools/watermark-removal/runs | Start Amicited Watermark Removal Run
*AmICitedGA4ReportsApi* | [**getAcquisitionQueries**](docs/AmICitedGA4ReportsApi.md#getacquisitionqueries) | **GET** /v2/amicited/ga4-reports/acquisition-revenue/queries | Get Acquisition Queries
*AmICitedGA4ReportsApi* | [**getAcquisitionRevenue**](docs/AmICitedGA4ReportsApi.md#getacquisitionrevenue) | **GET** /v2/amicited/ga4-reports/acquisition-revenue | Get Acquisition Revenue
*AmICitedGA4ReportsApi* | [**getCampaignPerformanceTimeSeries**](docs/AmICitedGA4ReportsApi.md#getcampaignperformancetimeseries) | **GET** /v2/amicited/ga4-reports/campaign-performance/time-series | Get Campaign Performance Time Series
*AmICitedGA4ReportsApi* | [**getConversionsLocationTimeSeries**](docs/AmICitedGA4ReportsApi.md#getconversionslocationtimeseries) | **GET** /v2/amicited/ga4-reports/conversions-location/time-series | Get Conversions Location Time Series
*AmICitedGA4ReportsApi* | [**getGa4Attribution**](docs/AmICitedGA4ReportsApi.md#getga4attribution) | **GET** /v2/amicited/ga4-reports/attribution | Get Ga4 Attribution
*AmICitedGA4ReportsApi* | [**getGa4CampaignPerformance**](docs/AmICitedGA4ReportsApi.md#getga4campaignperformance) | **GET** /v2/amicited/ga4-reports/campaign-performance | Get Ga4 Campaign Performance
*AmICitedGA4ReportsApi* | [**getGa4ConversionsLocation**](docs/AmICitedGA4ReportsApi.md#getga4conversionslocation) | **GET** /v2/amicited/ga4-reports/conversions-location | Get Ga4 Conversions Location
*AmICitedGA4ReportsApi* | [**getGa4LandingPages**](docs/AmICitedGA4ReportsApi.md#getga4landingpages) | **GET** /v2/amicited/ga4-reports/landing-pages | Get Ga4 Landing Pages
*AmICitedGA4ReportsApi* | [**getLandingPageTimeSeries**](docs/AmICitedGA4ReportsApi.md#getlandingpagetimeseries) | **GET** /v2/amicited/ga4-reports/landing-pages/time-series | Get Landing Page Time Series
*AmICitedGA4SettingsApi* | [**createIdentitySpace**](docs/AmICitedGA4SettingsApi.md#createidentityspace) | **POST** /v2/amicited/identity-spaces | Create Identity Space
*AmICitedGA4SettingsApi* | [**deleteIdentitySpace**](docs/AmICitedGA4SettingsApi.md#deleteidentityspace) | **DELETE** /v2/amicited/identity-spaces/{space_id} | Delete Identity Space
*AmICitedGA4SettingsApi* | [**getGa4CleansingDiagnostics**](docs/AmICitedGA4SettingsApi.md#getga4cleansingdiagnostics) | **GET** /v2/amicited/ga4-cleansing-rules/diagnostics | Get Ga4 Cleansing Diagnostics
*AmICitedGA4SettingsApi* | [**getGa4CleansingRules**](docs/AmICitedGA4SettingsApi.md#getga4cleansingrules) | **GET** /v2/amicited/ga4-cleansing-rules | Get Ga4 Cleansing Rules
*AmICitedGA4SettingsApi* | [**getGa4Settings**](docs/AmICitedGA4SettingsApi.md#getga4settings) | **GET** /v2/amicited/ga4-settings | Get Ga4 Settings
*AmICitedGA4SettingsApi* | [**getIdentitySpace**](docs/AmICitedGA4SettingsApi.md#getidentityspace) | **GET** /v2/amicited/identity-spaces/{space_id} | Get Identity Space
*AmICitedGA4SettingsApi* | [**listIdentitySpaces**](docs/AmICitedGA4SettingsApi.md#listidentityspaces) | **GET** /v2/amicited/identity-spaces | List Identity Spaces
*AmICitedGA4SettingsApi* | [**replaceGa4CleansingRules**](docs/AmICitedGA4SettingsApi.md#replacega4cleansingrules) | **PUT** /v2/amicited/ga4-cleansing-rules | Replace Ga4 Cleansing Rules
*AmICitedGA4SettingsApi* | [**updateGa4Settings**](docs/AmICitedGA4SettingsApi.md#updatega4settings) | **PUT** /v2/amicited/ga4-settings | Update Ga4 Settings
*AmICitedGA4SettingsApi* | [**updateIdentitySpace**](docs/AmICitedGA4SettingsApi.md#updateidentityspace) | **PATCH** /v2/amicited/identity-spaces/{space_id} | Update Identity Space
*AmICitedGooglePPCApi* | [**getGooglePpcCampaigns**](docs/AmICitedGooglePPCApi.md#getgoogleppccampaigns) | **GET** /v2/amicited/google-ppc-platform/campaigns | Get Google Ppc Campaigns
*AmICitedGooglePPCApi* | [**getGooglePpcCountries**](docs/AmICitedGooglePPCApi.md#getgoogleppccountries) | **GET** /v2/amicited/google-ppc-platform/countries | Get Google Ppc Countries
*AmICitedGooglePPCApi* | [**getGooglePpcDevices**](docs/AmICitedGooglePPCApi.md#getgoogleppcdevices) | **GET** /v2/amicited/google-ppc-platform/devices | Get Google Ppc Devices
*AmICitedGooglePPCApi* | [**getGooglePpcKeywordGraph**](docs/AmICitedGooglePPCApi.md#getgoogleppckeywordgraph) | **GET** /v2/amicited/google-ppc-platform/keyword-graph | Get Google Ppc Keyword Graph
*AmICitedGooglePPCApi* | [**getGooglePpcKeywords**](docs/AmICitedGooglePPCApi.md#getgoogleppckeywords) | **GET** /v2/amicited/google-ppc-platform/keywords | Get Google Ppc Keywords
*AmICitedGooglePPCApi* | [**getGooglePpcOverview**](docs/AmICitedGooglePPCApi.md#getgoogleppcoverview) | **GET** /v2/amicited/google-ppc-platform/overview | Get Google Ppc Overview
*AmICitedGooglePPCApi* | [**getGooglePpcSearchTerms**](docs/AmICitedGooglePPCApi.md#getgoogleppcsearchterms) | **GET** /v2/amicited/google-ppc-platform/search-terms | Get Google Ppc Search Terms
*AmICitedGoogleSearchConsoleApi* | [**deleteGscSitemap**](docs/AmICitedGoogleSearchConsoleApi.md#deletegscsitemap) | **DELETE** /v2/amicited/google-search-platform/sitemaps | Delete Gsc Sitemap
*AmICitedGoogleSearchConsoleApi* | [**getGscAdvancedReport**](docs/AmICitedGoogleSearchConsoleApi.md#getgscadvancedreport) | **GET** /v2/amicited/google-search-platform/advanced | Get Gsc Advanced Report
*AmICitedGoogleSearchConsoleApi* | [**getGscCountries**](docs/AmICitedGoogleSearchConsoleApi.md#getgsccountries) | **GET** /v2/amicited/google-search-platform/countries | Get Gsc Countries
*AmICitedGoogleSearchConsoleApi* | [**getGscCountryInsights**](docs/AmICitedGoogleSearchConsoleApi.md#getgsccountryinsights) | **GET** /v2/amicited/google-search-platform/countries/insights | Get Gsc Country Insights
*AmICitedGoogleSearchConsoleApi* | [**getGscDevices**](docs/AmICitedGoogleSearchConsoleApi.md#getgscdevices) | **GET** /v2/amicited/google-search-platform/devices | Get Gsc Devices
*AmICitedGoogleSearchConsoleApi* | [**getGscDirectories**](docs/AmICitedGoogleSearchConsoleApi.md#getgscdirectories) | **GET** /v2/amicited/google-search-platform/directories | Get Gsc Directories
*AmICitedGoogleSearchConsoleApi* | [**getGscHourlyInsight**](docs/AmICitedGoogleSearchConsoleApi.md#getgschourlyinsight) | **GET** /v2/amicited/google-search-platform/hourly-insights | Get Gsc Hourly Insight
*AmICitedGoogleSearchConsoleApi* | [**getGscIndexCoverage**](docs/AmICitedGoogleSearchConsoleApi.md#getgscindexcoverage) | **GET** /v2/amicited/google-search-platform/index-coverage | Get Gsc Index Coverage
*AmICitedGoogleSearchConsoleApi* | [**getGscOverview**](docs/AmICitedGoogleSearchConsoleApi.md#getgscoverview) | **GET** /v2/amicited/google-search-platform/overview | Get Gsc Overview
*AmICitedGoogleSearchConsoleApi* | [**getGscPages**](docs/AmICitedGoogleSearchConsoleApi.md#getgscpages) | **GET** /v2/amicited/google-search-platform/pages | Get Gsc Pages
*AmICitedGoogleSearchConsoleApi* | [**getGscQueries**](docs/AmICitedGoogleSearchConsoleApi.md#getgscqueries) | **GET** /v2/amicited/google-search-platform/queries | Get Gsc Queries
*AmICitedGoogleSearchConsoleApi* | [**inspectGscUrl**](docs/AmICitedGoogleSearchConsoleApi.md#inspectgscurl) | **POST** /v2/amicited/google-search-platform/url-inspection | Inspect Gsc Url
*AmICitedGoogleSearchConsoleApi* | [**listGscSitemaps**](docs/AmICitedGoogleSearchConsoleApi.md#listgscsitemaps) | **GET** /v2/amicited/google-search-platform/sitemaps | List Gsc Sitemaps
*AmICitedGoogleSearchConsoleApi* | [**requestGscIndexing**](docs/AmICitedGoogleSearchConsoleApi.md#requestgscindexing) | **POST** /v2/amicited/google-search-platform/indexing | Request Gsc Indexing
*AmICitedGoogleSearchConsoleApi* | [**requestGscIndexingBatch**](docs/AmICitedGoogleSearchConsoleApi.md#requestgscindexingbatch) | **POST** /v2/amicited/google-search-platform/indexing/batch | Request Gsc Indexing Batch
*AmICitedGoogleSearchConsoleApi* | [**setGscAutoIndexing**](docs/AmICitedGoogleSearchConsoleApi.md#setgscautoindexing) | **PATCH** /v2/amicited/google-search-platform/auto-indexing | Set Gsc Auto Indexing
*AmICitedGoogleSearchConsoleApi* | [**submitGscSitemap**](docs/AmICitedGoogleSearchConsoleApi.md#submitgscsitemap) | **POST** /v2/amicited/google-search-platform/sitemaps | Submit Gsc Sitemap
*AmICitedGoogleSearchConsoleApi* | [**validateGscUrlSchema**](docs/AmICitedGoogleSearchConsoleApi.md#validategscurlschema) | **POST** /v2/amicited/google-search-platform/schema-validation | Validate Gsc Url Schema
*AmICitedImagesApi* | [**generateAmicitedImages**](docs/AmICitedImagesApi.md#generateamicitedimages) | **POST** /v2/amicited/images/generate | Generate Amicited Images
*AmICitedImportantEventsApi* | [**getImportantEventCountries**](docs/AmICitedImportantEventsApi.md#getimportanteventcountries) | **GET** /v2/amicited/important-events/countries | Get Important Event Countries
*AmICitedImportantEventsApi* | [**getImportantEventImpact**](docs/AmICitedImportantEventsApi.md#getimportanteventimpact) | **GET** /v2/amicited/important-events/impact | Get Important Event Impact
*AmICitedImportantEventsApi* | [**getImportantEventImpactBatch**](docs/AmICitedImportantEventsApi.md#getimportanteventimpactbatch) | **GET** /v2/amicited/important-events/impact/batch | Get Important Event Impact Batch
*AmICitedImportantEventsApi* | [**getImportantEventImpactMetrics**](docs/AmICitedImportantEventsApi.md#getimportanteventimpactmetrics) | **GET** /v2/amicited/important-events/impact/metrics | Get Important Event Impact Metrics
*AmICitedImportantEventsApi* | [**getImportantEventProfile**](docs/AmICitedImportantEventsApi.md#getimportanteventprofile) | **GET** /v2/amicited/important-events/profile | Get Important Event Profile
*AmICitedImportantEventsApi* | [**getImportantEvents**](docs/AmICitedImportantEventsApi.md#getimportantevents) | **GET** /v2/amicited/important-events | Get Important Events
*AmICitedImportantEventsApi* | [**updateImportantEventProfile**](docs/AmICitedImportantEventsApi.md#updateimportanteventprofile) | **PUT** /v2/amicited/important-events/profile | Update Important Event Profile
*AmICitedInboxApi* | [**getUnreadCount**](docs/AmICitedInboxApi.md#getunreadcount) | **GET** /v2/amicited/inbox/unread-count | Get Unread Count
*AmICitedInboxApi* | [**getWorkspaceUnreadCount**](docs/AmICitedInboxApi.md#getworkspaceunreadcount) | **GET** /v2/amicited/inbox/workspace/unread-count | Get Workspace Unread Count
*AmICitedInboxApi* | [**listInboxEntries**](docs/AmICitedInboxApi.md#listinboxentries) | **GET** /v2/amicited/inbox | List Inbox Entries
*AmICitedInboxApi* | [**listWorkspaceInboxEntries**](docs/AmICitedInboxApi.md#listworkspaceinboxentries) | **GET** /v2/amicited/inbox/workspace | List Workspace Inbox Entries
*AmICitedInboxApi* | [**markAmicitedInboxAllRead**](docs/AmICitedInboxApi.md#markamicitedinboxallread) | **POST** /v2/amicited/inbox/read-all | Mark Amicited Inbox All Read
*AmICitedInboxApi* | [**markAmicitedInboxEntryRead**](docs/AmICitedInboxApi.md#markamicitedinboxentryread) | **POST** /v2/amicited/inbox/{entry_id}/read | Mark Amicited Inbox Entry Read
*AmICitedInboxApi* | [**markKindsRead**](docs/AmICitedInboxApi.md#markkindsread) | **POST** /v2/amicited/inbox/read-kinds | Mark Kinds Read
*AmICitedInboxApi* | [**markWorkspaceAllRead**](docs/AmICitedInboxApi.md#markworkspaceallread) | **POST** /v2/amicited/inbox/workspace/read-all | Mark Workspace All Read
*AmICitedInstagramApi* | [**getInstagramReport**](docs/AmICitedInstagramApi.md#getinstagramreport) | **GET** /v2/amicited/social-insights/report | Get Instagram Report
*AmICitedIssuesApi* | [**listIssues**](docs/AmICitedIssuesApi.md#listissues) | **GET** /v2/amicited/issues | List Issues
*AmICitedIssuesApi* | [**setIssueStatus**](docs/AmICitedIssuesApi.md#setissuestatus) | **PATCH** /v2/amicited/issues/{issue_id} | Set Issue Status
*AmICitedIssuesApi* | [**startIssueScan**](docs/AmICitedIssuesApi.md#startissuescan) | **POST** /v2/amicited/issues/scan | Start Issue Scan
*AmICitedIssuesApi* | [**turnOnWeeklyAgent**](docs/AmICitedIssuesApi.md#turnonweeklyagent) | **POST** /v2/amicited/issues/weekly-agent | Turn On Weekly Agent
*AmICitedKeywordListsApi* | [**addKeywordsToList**](docs/AmICitedKeywordListsApi.md#addkeywordstolist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords | Add Keywords To List
*AmICitedKeywordListsApi* | [**createKeywordList**](docs/AmICitedKeywordListsApi.md#createkeywordlist) | **POST** /v2/amicited/keyword-lists | Create Keyword List
*AmICitedKeywordListsApi* | [**deleteKeywordList**](docs/AmICitedKeywordListsApi.md#deletekeywordlist) | **DELETE** /v2/amicited/keyword-lists/{list_id} | Delete Keyword List
*AmICitedKeywordListsApi* | [**getKeywordList**](docs/AmICitedKeywordListsApi.md#getkeywordlist) | **GET** /v2/amicited/keyword-lists/{list_id} | Get Keyword List
*AmICitedKeywordListsApi* | [**listKeywordLists**](docs/AmICitedKeywordListsApi.md#listkeywordlists) | **GET** /v2/amicited/keyword-lists | List Keyword Lists
*AmICitedKeywordListsApi* | [**removeKeywordsFromList**](docs/AmICitedKeywordListsApi.md#removekeywordsfromlist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords/remove | Remove Keywords From List
*AmICitedKeywordListsApi* | [**updateKeywordList**](docs/AmICitedKeywordListsApi.md#updatekeywordlist) | **PATCH** /v2/amicited/keyword-lists/{list_id} | Update Keyword List
*AmICitedKeywordPlannerApi* | [**discoverKeywordIdeas**](docs/AmICitedKeywordPlannerApi.md#discoverkeywordideas) | **POST** /v2/amicited/keyword-planner/ideas | Discover Keyword Ideas
*AmICitedKeywordPlannerApi* | [**getKeywordPlannerDemand**](docs/AmICitedKeywordPlannerApi.md#getkeywordplannerdemand) | **POST** /v2/amicited/keyword-planner/demand | Get Keyword Planner Demand
*AmICitedKeywordPlannerApi* | [**getKeywordPlannerStatus**](docs/AmICitedKeywordPlannerApi.md#getkeywordplannerstatus) | **GET** /v2/amicited/keyword-planner/status | Get Keyword Planner Status
*AmICitedKeywordPlannerApi* | [**getPromptKeywordResearch**](docs/AmICitedKeywordPlannerApi.md#getpromptkeywordresearch) | **GET** /v2/amicited/keyword-planner/prompt-research | Get Prompt Keyword Research
*AmICitedKeywordPlannerApi* | [**researchPromptKeywords**](docs/AmICitedKeywordPlannerApi.md#researchpromptkeywords) | **POST** /v2/amicited/keyword-planner/prompt-research | Research Prompt Keywords
*AmICitedKeywordResearchApi* | [**getKeywordResearchHistoryItem**](docs/AmICitedKeywordResearchApi.md#getkeywordresearchhistoryitem) | **GET** /v2/amicited/keyword-research/history/{search_id} | Get Keyword Research History Item
*AmICitedKeywordResearchApi* | [**listKeywordResearchHistory**](docs/AmICitedKeywordResearchApi.md#listkeywordresearchhistory) | **GET** /v2/amicited/keyword-research/history | List Keyword Research History
*AmICitedKeywordResearchApi* | [**searchKeywords**](docs/AmICitedKeywordResearchApi.md#searchkeywords) | **POST** /v2/amicited/keyword-research/search | Search Keywords
*AmICitedKeywordResearchApi* | [**suggestSeedKeywords**](docs/AmICitedKeywordResearchApi.md#suggestseedkeywords) | **POST** /v2/amicited/keyword-research/seed-suggestions | Suggest Seed Keywords
*AmICitedKeywordsApi* | [**aiKeywordSearchVolume**](docs/AmICitedKeywordsApi.md#aikeywordsearchvolume) | **POST** /v2/amicited/keywords/ai-search-volume | Ai Keyword Search Volume
*AmICitedKeywordsApi* | [**getAiKeywordSearchVolume**](docs/AmICitedKeywordsApi.md#getaikeywordsearchvolume) | **GET** /v2/amicited/keywords/ai-search-volume/{request_id} | Get Ai Keyword Search Volume
*AmICitedKeywordsApi* | [**getUnifiedKeywords**](docs/AmICitedKeywordsApi.md#getunifiedkeywords) | **GET** /v2/amicited/keywords/unified | Get Unified Keywords
*AmICitedKeywordsApi* | [**rankedKeywordsForUrl**](docs/AmICitedKeywordsApi.md#rankedkeywordsforurl) | **POST** /v2/amicited/keywords/ranked-for-url | Ranked Keywords For Url
*AmICitedLinkBuildingApi* | [**applyNow**](docs/AmICitedLinkBuildingApi.md#applynow) | **POST** /v2/amicited/domains/{domain_id}/link-building/apply | Apply Now
*AmICitedLinkBuildingApi* | [**createRule**](docs/AmICitedLinkBuildingApi.md#createrule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules | Create Rule
*AmICitedLinkBuildingApi* | [**deleteRule**](docs/AmICitedLinkBuildingApi.md#deleterule) | **DELETE** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Delete Rule
*AmICitedLinkBuildingApi* | [**deleteRulesBulk**](docs/AmICitedLinkBuildingApi.md#deleterulesbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-delete | Delete Rules Bulk
*AmICitedLinkBuildingApi* | [**disableSuggestion**](docs/AmICitedLinkBuildingApi.md#disablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/disable | Disable Suggestion
*AmICitedLinkBuildingApi* | [**enableSuggestion**](docs/AmICitedLinkBuildingApi.md#enablesuggestion) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/{suggestion_id}/enable | Enable Suggestion
*AmICitedLinkBuildingApi* | [**exportPlacements**](docs/AmICitedLinkBuildingApi.md#exportplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements/export | Export Placements
*AmICitedLinkBuildingApi* | [**exportRules**](docs/AmICitedLinkBuildingApi.md#exportrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/export | Export Rules
*AmICitedLinkBuildingApi* | [**exportRuns**](docs/AmICitedLinkBuildingApi.md#exportruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs/export | Export Runs
*AmICitedLinkBuildingApi* | [**exportSuggestions**](docs/AmICitedLinkBuildingApi.md#exportsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/export | Export Suggestions
*AmICitedLinkBuildingApi* | [**generateNow**](docs/AmICitedLinkBuildingApi.md#generatenow) | **POST** /v2/amicited/domains/{domain_id}/link-building/generate | Generate Now
*AmICitedLinkBuildingApi* | [**getCapacity**](docs/AmICitedLinkBuildingApi.md#getcapacity) | **GET** /v2/amicited/domains/{domain_id}/link-building/capacity | Get Capacity
*AmICitedLinkBuildingApi* | [**getRule**](docs/AmICitedLinkBuildingApi.md#getrule) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Get Rule
*AmICitedLinkBuildingApi* | [**getSettings**](docs/AmICitedLinkBuildingApi.md#getsettings) | **GET** /v2/amicited/domains/{domain_id}/link-building/settings | Get Settings
*AmICitedLinkBuildingApi* | [**importRulesCsv**](docs/AmICitedLinkBuildingApi.md#importrulescsv) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/import | Import Rules Csv
*AmICitedLinkBuildingApi* | [**listLocales**](docs/AmICitedLinkBuildingApi.md#listlocales) | **GET** /v2/amicited/domains/{domain_id}/link-building/locales | List Locales
*AmICitedLinkBuildingApi* | [**listPlacements**](docs/AmICitedLinkBuildingApi.md#listplacements) | **GET** /v2/amicited/domains/{domain_id}/link-building/placements | List Placements
*AmICitedLinkBuildingApi* | [**listRules**](docs/AmICitedLinkBuildingApi.md#listrules) | **GET** /v2/amicited/domains/{domain_id}/link-building/rules | List Rules
*AmICitedLinkBuildingApi* | [**listRuns**](docs/AmICitedLinkBuildingApi.md#listruns) | **GET** /v2/amicited/domains/{domain_id}/link-building/runs | List Runs
*AmICitedLinkBuildingApi* | [**listSuggestions**](docs/AmICitedLinkBuildingApi.md#listsuggestions) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions | List Suggestions
*AmICitedLinkBuildingApi* | [**pauseRule**](docs/AmICitedLinkBuildingApi.md#pauserule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/pause | Pause Rule
*AmICitedLinkBuildingApi* | [**previewUrl**](docs/AmICitedLinkBuildingApi.md#previewurl) | **GET** /v2/amicited/domains/{domain_id}/link-building/suggestions/preview | Preview Url
*AmICitedLinkBuildingApi* | [**refreshPageSuggestions**](docs/AmICitedLinkBuildingApi.md#refreshpagesuggestions) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/pages/refresh | Refresh Page Suggestions
*AmICitedLinkBuildingApi* | [**removeAll**](docs/AmICitedLinkBuildingApi.md#removeall) | **POST** /v2/amicited/domains/{domain_id}/link-building/remove | Remove All
*AmICitedLinkBuildingApi* | [**resumeRule**](docs/AmICitedLinkBuildingApi.md#resumerule) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id}/resume | Resume Rule
*AmICitedLinkBuildingApi* | [**setRulesLocaleBulk**](docs/AmICitedLinkBuildingApi.md#setruleslocalebulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-locale | Set Rules Locale Bulk
*AmICitedLinkBuildingApi* | [**setRulesPriorityBulk**](docs/AmICitedLinkBuildingApi.md#setrulesprioritybulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-priority | Set Rules Priority Bulk
*AmICitedLinkBuildingApi* | [**setRulesStatusBulk**](docs/AmICitedLinkBuildingApi.md#setrulesstatusbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/rules/bulk-status | Set Rules Status Bulk
*AmICitedLinkBuildingApi* | [**setSuggestionsEnabledBulk**](docs/AmICitedLinkBuildingApi.md#setsuggestionsenabledbulk) | **POST** /v2/amicited/domains/{domain_id}/link-building/suggestions/bulk-enabled | Set Suggestions Enabled Bulk
*AmICitedLinkBuildingApi* | [**updateRule**](docs/AmICitedLinkBuildingApi.md#updaterule) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/rules/{rule_id} | Update Rule
*AmICitedLinkBuildingApi* | [**updateSettings**](docs/AmICitedLinkBuildingApi.md#updatesettings) | **PATCH** /v2/amicited/domains/{domain_id}/link-building/settings | Update Settings
*AmICitedLinkExchangeApi* | [**analyseLinkOfferSource**](docs/AmICitedLinkExchangeApi.md#analyselinkoffersource) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/analyse-source | Analyse Link Offer Source
*AmICitedLinkExchangeApi* | [**appendLinkPartnerDomains**](docs/AmICitedLinkExchangeApi.md#appendlinkpartnerdomains) | **POST** /v2/amicited/link-partners/{partner_id}/offered-domains | Append Link Partner Domains
*AmICitedLinkExchangeApi* | [**appendLinkPublicProfileDomains**](docs/AmICitedLinkExchangeApi.md#appendlinkpublicprofiledomains) | **POST** /v2/amicited/link-partners/public-profile/offered-domains | Append Link Public Profile Domains
*AmICitedLinkExchangeApi* | [**createFirstLinkTarget**](docs/AmICitedLinkExchangeApi.md#createfirstlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets/first | Create First Link Target
*AmICitedLinkExchangeApi* | [**createLinkPartner**](docs/AmICitedLinkExchangeApi.md#createlinkpartner) | **POST** /v2/amicited/link-partners | Create Link Partner
*AmICitedLinkExchangeApi* | [**createLinkPublicProfile**](docs/AmICitedLinkExchangeApi.md#createlinkpublicprofile) | **POST** /v2/amicited/link-partners/public-profile | Create Link Public Profile
*AmICitedLinkExchangeApi* | [**createLinkTarget**](docs/AmICitedLinkExchangeApi.md#createlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets | Create Link Target
*AmICitedLinkExchangeApi* | [**deleteLinkPartner**](docs/AmICitedLinkExchangeApi.md#deletelinkpartner) | **DELETE** /v2/amicited/link-partners/{partner_id} | Delete Link Partner
*AmICitedLinkExchangeApi* | [**deleteLinkPartnerDomain**](docs/AmICitedLinkExchangeApi.md#deletelinkpartnerdomain) | **DELETE** /v2/amicited/link-partners/{partner_id}/offered-domains/{domain} | Delete Link Partner Domain
*AmICitedLinkExchangeApi* | [**deleteLinkPublicProfile**](docs/AmICitedLinkExchangeApi.md#deletelinkpublicprofile) | **DELETE** /v2/amicited/link-partners/public-profile | Delete Link Public Profile
*AmICitedLinkExchangeApi* | [**deleteLinkTarget**](docs/AmICitedLinkExchangeApi.md#deletelinktarget) | **DELETE** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Delete Link Target
*AmICitedLinkExchangeApi* | [**evaluateLinkOffer**](docs/AmICitedLinkExchangeApi.md#evaluatelinkoffer) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/evaluate | Evaluate Link Offer
*AmICitedLinkExchangeApi* | [**getLinkPartner**](docs/AmICitedLinkExchangeApi.md#getlinkpartner) | **GET** /v2/amicited/link-partners/{partner_id} | Get Link Partner
*AmICitedLinkExchangeApi* | [**getLinkPublicProfile**](docs/AmICitedLinkExchangeApi.md#getlinkpublicprofile) | **GET** /v2/amicited/link-partners/public-profile | Get Link Public Profile
*AmICitedLinkExchangeApi* | [**getLinkTargetAnchorMix**](docs/AmICitedLinkExchangeApi.md#getlinktargetanchormix) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/anchors | Get Link Target Anchor Mix
*AmICitedLinkExchangeApi* | [**getLinkTargetImpact**](docs/AmICitedLinkExchangeApi.md#getlinktargetimpact) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/impact | Get Link Target Impact
*AmICitedLinkExchangeApi* | [**listLinkPartnerPriceCurrencies**](docs/AmICitedLinkExchangeApi.md#listlinkpartnerpricecurrencies) | **GET** /v2/amicited/link-partners/currencies | List Link Partner Price Currencies
*AmICitedLinkExchangeApi* | [**listLinkPartners**](docs/AmICitedLinkExchangeApi.md#listlinkpartners) | **GET** /v2/amicited/link-partners | List Link Partners
*AmICitedLinkExchangeApi* | [**listLinkTargets**](docs/AmICitedLinkExchangeApi.md#listlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets | List Link Targets
*AmICitedLinkExchangeApi* | [**suggestLinkTargets**](docs/AmICitedLinkExchangeApi.md#suggestlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/target-candidates | Suggest Link Targets
*AmICitedLinkExchangeApi* | [**updateLinkPartner**](docs/AmICitedLinkExchangeApi.md#updatelinkpartner) | **PATCH** /v2/amicited/link-partners/{partner_id} | Update Link Partner
*AmICitedLinkExchangeApi* | [**updateLinkPublicProfile**](docs/AmICitedLinkExchangeApi.md#updatelinkpublicprofile) | **PATCH** /v2/amicited/link-partners/public-profile | Update Link Public Profile
*AmICitedLinkExchangeApi* | [**updateLinkTarget**](docs/AmICitedLinkExchangeApi.md#updatelinktarget) | **PATCH** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Update Link Target
*AmICitedLinkResearchApi* | [**addLinkProspect**](docs/AmICitedLinkResearchApi.md#addlinkprospect) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects | Add Link Prospect
*AmICitedLinkResearchApi* | [**getAuthorityFlow**](docs/AmICitedLinkResearchApi.md#getauthorityflow) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/authority-flow | Get Authority Flow
*AmICitedLinkResearchApi* | [**getBrokenPages**](docs/AmICitedLinkResearchApi.md#getbrokenpages) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Get Broken Pages
*AmICitedLinkResearchApi* | [**getCompetitorBacklinks**](docs/AmICitedLinkResearchApi.md#getcompetitorbacklinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Get Competitor Backlinks
*AmICitedLinkResearchApi* | [**getCompetitorGap**](docs/AmICitedLinkResearchApi.md#getcompetitorgap) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Get Competitor Gap
*AmICitedLinkResearchApi* | [**getCompetitorGapPages**](docs/AmICitedLinkResearchApi.md#getcompetitorgappages) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Get Competitor Gap Pages
*AmICitedLinkResearchApi* | [**getPartnerNetwork**](docs/AmICitedLinkResearchApi.md#getpartnernetwork) | **GET** /v2/amicited/domains/{domain_id}/link-research/partner-network | Get Partner Network
*AmICitedLinkResearchApi* | [**listCitedProspects**](docs/AmICitedLinkResearchApi.md#listcitedprospects) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/cited | List Cited Prospects
*AmICitedLinkResearchApi* | [**listCompetitorBacklinkLookups**](docs/AmICitedLinkResearchApi.md#listcompetitorbacklinklookups) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks | List Competitor Backlink Lookups
*AmICitedLinkResearchApi* | [**listLostLinks**](docs/AmICitedLinkResearchApi.md#listlostlinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/lost-links | List Lost Links
*AmICitedLinkResearchApi* | [**refreshBacklinkPages**](docs/AmICitedLinkResearchApi.md#refreshbacklinkpages) | **POST** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Refresh Backlink Pages
*AmICitedLinkResearchApi* | [**runCompetitorBacklinks**](docs/AmICitedLinkResearchApi.md#runcompetitorbacklinks) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Run Competitor Backlinks
*AmICitedLinkResearchApi* | [**runCompetitorGap**](docs/AmICitedLinkResearchApi.md#runcompetitorgap) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Run Competitor Gap
*AmICitedLinkResearchApi* | [**runCompetitorGapPages**](docs/AmICitedLinkResearchApi.md#runcompetitorgappages) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Run Competitor Gap Pages
*AmICitedLinkResearchApi* | [**runPartnerNetwork**](docs/AmICitedLinkResearchApi.md#runpartnernetwork) | **POST** /v2/amicited/domains/{domain_id}/link-research/partner-network | Run Partner Network
*AmICitedLinkedInApi* | [**getAudience**](docs/AmICitedLinkedInApi.md#getaudience) | **GET** /v2/amicited/linkedin-platform/audience | Get Audience
*AmICitedLinkedInApi* | [**getBudgets**](docs/AmICitedLinkedInApi.md#getbudgets) | **GET** /v2/amicited/linkedin-platform/budgets | Get Budgets
*AmICitedLinkedInApi* | [**getCampaignGroups**](docs/AmICitedLinkedInApi.md#getcampaigngroups) | **GET** /v2/amicited/linkedin-platform/campaign-groups | Get Campaign Groups
*AmICitedLinkedInApi* | [**getCompanies**](docs/AmICitedLinkedInApi.md#getcompanies) | **GET** /v2/amicited/linkedin-platform/companies | Get Companies
*AmICitedLinkedInApi* | [**getConversions**](docs/AmICitedLinkedInApi.md#getconversions) | **GET** /v2/amicited/linkedin-platform/conversions | Get Conversions
*AmICitedLinkedInApi* | [**getCostTrends**](docs/AmICitedLinkedInApi.md#getcosttrends) | **GET** /v2/amicited/linkedin-platform/cost-trends | Get Cost Trends
*AmICitedLinkedInApi* | [**getCreatives**](docs/AmICitedLinkedInApi.md#getcreatives) | **GET** /v2/amicited/linkedin-platform/creatives | Get Creatives
*AmICitedLinkedInApi* | [**getFrequency**](docs/AmICitedLinkedInApi.md#getfrequency) | **GET** /v2/amicited/linkedin-platform/frequency | Get Frequency
*AmICitedLinkedInApi* | [**getLinkedinCampaigns**](docs/AmICitedLinkedInApi.md#getlinkedincampaigns) | **GET** /v2/amicited/linkedin-platform/campaigns | Get Linkedin Campaigns
*AmICitedLinkedInApi* | [**getLinkedinPerformance**](docs/AmICitedLinkedInApi.md#getlinkedinperformance) | **GET** /v2/amicited/linkedin-platform/performance | Get Linkedin Performance
*AmICitedLinkedInApi* | [**getMovers**](docs/AmICitedLinkedInApi.md#getmovers) | **GET** /v2/amicited/linkedin-platform/movers | Get Movers
*AmICitedLinkedInApi* | [**getPacing**](docs/AmICitedLinkedInApi.md#getpacing) | **GET** /v2/amicited/linkedin-platform/pacing | Get Pacing
*AmICitedLinkedInApi* | [**getRestatement**](docs/AmICitedLinkedInApi.md#getrestatement) | **GET** /v2/amicited/linkedin-platform/restatement | Get Restatement
*AmICitedLinkedInApi* | [**getWeekday**](docs/AmICitedLinkedInApi.md#getweekday) | **GET** /v2/amicited/linkedin-platform/weekday | Get Weekday
*AmICitedLlmsTxtReviewApi* | [**getLlmsReviewComparison**](docs/AmICitedLlmsTxtReviewApi.md#getllmsreviewcomparison) | **GET** /v2/amicited/domains/{domain_id}/llms-review/comparison | Get Llms Review Comparison
*AmICitedLlmsTxtReviewApi* | [**getLlmsReviewLatest**](docs/AmICitedLlmsTxtReviewApi.md#getllmsreviewlatest) | **GET** /v2/amicited/domains/{domain_id}/llms-review/latest | Get Llms Review Latest
*AmICitedLlmsTxtReviewApi* | [**regenerateLlmsReview**](docs/AmICitedLlmsTxtReviewApi.md#regeneratellmsreview) | **POST** /v2/amicited/domains/{domain_id}/llms-review/regenerate | Regenerate Llms Review
*AmICitedLlmsTxtReviewApi* | [**reprocessCompetitorLlmsReviews**](docs/AmICitedLlmsTxtReviewApi.md#reprocesscompetitorllmsreviews) | **POST** /v2/amicited/domains/{domain_id}/llms-review/reprocess-competitors | Reprocess Competitor Llms Reviews
*AmICitedLocalResultsApi* | [**submitAmicitedLocalResults**](docs/AmICitedLocalResultsApi.md#submitamicitedlocalresults) | **POST** /v2/amicited/local-results | Submit Amicited Local Results
*AmICitedMCPApi* | [**getAmicitedMcpConnection**](docs/AmICitedMCPApi.md#getamicitedmcpconnection) | **GET** /v2/amicited/mcp | Get Amicited Mcp Connection
*AmICitedMCPApi* | [**listAmicitedMcpConnections**](docs/AmICitedMCPApi.md#listamicitedmcpconnections) | **GET** /v2/amicited/mcp/connections | List Amicited Mcp Connections
*AmICitedMCPApi* | [**revokeAmicitedMcpConnection**](docs/AmICitedMCPApi.md#revokeamicitedmcpconnection) | **DELETE** /v2/amicited/mcp/connections/{connection_id} | Revoke Amicited Mcp Connection
*AmICitedMarketingMixApi* | [**cancelJob**](docs/AmICitedMarketingMixApi.md#canceljob) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id}/cancel | Cancel Job
*AmICitedMarketingMixApi* | [**createModel**](docs/AmICitedMarketingMixApi.md#createmodel) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models | Create Model
*AmICitedMarketingMixApi* | [**deleteModel**](docs/AmICitedMarketingMixApi.md#deletemodel) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Delete Model
*AmICitedMarketingMixApi* | [**deleteVersion**](docs/AmICitedMarketingMixApi.md#deleteversion) | **DELETE** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Delete Version
*AmICitedMarketingMixApi* | [**getCampaignGroupSuggestion**](docs/AmICitedMarketingMixApi.md#getcampaigngroupsuggestion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions/{task_id} | Get Campaign Group Suggestion
*AmICitedMarketingMixApi* | [**getJob**](docs/AmICitedMarketingMixApi.md#getjob) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs/{job_id} | Get Job
*AmICitedMarketingMixApi* | [**getModel**](docs/AmICitedMarketingMixApi.md#getmodel) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Get Model
*AmICitedMarketingMixApi* | [**getStatus**](docs/AmICitedMarketingMixApi.md#getstatus) | **GET** /v2/amicited/marketing-mix | Get Status
*AmICitedMarketingMixApi* | [**getVersion**](docs/AmICitedMarketingMixApi.md#getversion) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions/{version_id} | Get Version
*AmICitedMarketingMixApi* | [**listCampaigns**](docs/AmICitedMarketingMixApi.md#listcampaigns) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/campaigns | List Campaigns
*AmICitedMarketingMixApi* | [**listGa4Events**](docs/AmICitedMarketingMixApi.md#listga4events) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/ga4-events | List Ga4 Events
*AmICitedMarketingMixApi* | [**listJobs**](docs/AmICitedMarketingMixApi.md#listjobs) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/jobs | List Jobs
*AmICitedMarketingMixApi* | [**listModels**](docs/AmICitedMarketingMixApi.md#listmodels) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models | List Models
*AmICitedMarketingMixApi* | [**listScenarios**](docs/AmICitedMarketingMixApi.md#listscenarios) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | List Scenarios
*AmICitedMarketingMixApi* | [**listVersions**](docs/AmICitedMarketingMixApi.md#listversions) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/versions | List Versions
*AmICitedMarketingMixApi* | [**readiness**](docs/AmICitedMarketingMixApi.md#readiness) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/readiness | Readiness
*AmICitedMarketingMixApi* | [**scenario**](docs/AmICitedMarketingMixApi.md#scenario) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/scenarios | Scenario
*AmICitedMarketingMixApi* | [**sourceMetadata**](docs/AmICitedMarketingMixApi.md#sourcemetadata) | **GET** /v2/amicited/domains/{domain_id}/marketing-mix/source-metadata | Source Metadata
*AmICitedMarketingMixApi* | [**startCampaignGroupSuggestion**](docs/AmICitedMarketingMixApi.md#startcampaigngroupsuggestion) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/campaign-group-suggestions | Start Campaign Group Suggestion
*AmICitedMarketingMixApi* | [**train**](docs/AmICitedMarketingMixApi.md#train) | **POST** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id}/train | Train
*AmICitedMarketingMixApi* | [**updateModel**](docs/AmICitedMarketingMixApi.md#updatemodel) | **PATCH** /v2/amicited/domains/{domain_id}/marketing-mix/models/{model_id} | Update Model
*AmICitedMetaApi* | [**getAdsetEfficiency**](docs/AmICitedMetaApi.md#getadsetefficiency) | **GET** /v2/amicited/meta-platform/audience-efficiency | Get Adset Efficiency
*AmICitedMetaApi* | [**getAttributionReality**](docs/AmICitedMetaApi.md#getattributionreality) | **GET** /v2/amicited/meta-platform/attribution-reality | Get Attribution Reality
*AmICitedMetaApi* | [**getDayparting**](docs/AmICitedMetaApi.md#getdayparting) | **GET** /v2/amicited/meta-platform/dayparting | Get Dayparting
*AmICitedMetaApi* | [**getMetaCampaigns**](docs/AmICitedMetaApi.md#getmetacampaigns) | **GET** /v2/amicited/meta-platform/campaigns | Get Meta Campaigns
*AmICitedMetaApi* | [**getMetaPerformance**](docs/AmICitedMetaApi.md#getmetaperformance) | **GET** /v2/amicited/meta-platform/performance | Get Meta Performance
*AmICitedMetaApi* | [**getMetaScaling**](docs/AmICitedMetaApi.md#getmetascaling) | **GET** /v2/amicited/meta-platform/scaling | Get Meta Scaling
*AmICitedMetaApi* | [**getNewCustomerCac**](docs/AmICitedMetaApi.md#getnewcustomercac) | **GET** /v2/amicited/meta-platform/new-customer-cac | Get New Customer Cac
*AmICitedMetaApi* | [**getProfitTrueRoas**](docs/AmICitedMetaApi.md#getprofittrueroas) | **GET** /v2/amicited/meta-platform/profit-true-roas | Get Profit True Roas
*AmICitedMetaApi* | [**getSaturation**](docs/AmICitedMetaApi.md#getsaturation) | **GET** /v2/amicited/meta-platform/saturation | Get Saturation
*AmICitedPlatformConnectionsApi* | [**confirmImport**](docs/AmICitedPlatformConnectionsApi.md#confirmimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import | Confirm Import
*AmICitedPlatformConnectionsApi* | [**createImportQuote**](docs/AmICitedPlatformConnectionsApi.md#createimportquote) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-quote | Create Import Quote
*AmICitedPlatformConnectionsApi* | [**deleteDomainPlatformConnection**](docs/AmICitedPlatformConnectionsApi.md#deletedomainplatformconnection) | **DELETE** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Delete Domain Platform Connection
*AmICitedPlatformConnectionsApi* | [**getDomainPlatformConnection**](docs/AmICitedPlatformConnectionsApi.md#getdomainplatformconnection) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Get Domain Platform Connection
*AmICitedPlatformConnectionsApi* | [**listAvailablePlatformResources**](docs/AmICitedPlatformConnectionsApi.md#listavailableplatformresources) | **GET** /v2/amicited/platform-connections/resources/{platform} | List Available Platform Resources
*AmICitedPlatformConnectionsApi* | [**listDomainPlatformConnections**](docs/AmICitedPlatformConnectionsApi.md#listdomainplatformconnections) | **GET** /v2/amicited/platform-connections/domains/{domain_id} | List Domain Platform Connections
*AmICitedPlatformConnectionsApi* | [**listImportOptions**](docs/AmICitedPlatformConnectionsApi.md#listimportoptions) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/import-options | List Import Options
*AmICitedPlatformConnectionsApi* | [**listMetaCampaigns**](docs/AmICitedPlatformConnectionsApi.md#listmetacampaigns) | **GET** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns | List Meta Campaigns
*AmICitedPlatformConnectionsApi* | [**listPlatformSyncStatuses**](docs/AmICitedPlatformConnectionsApi.md#listplatformsyncstatuses) | **GET** /v2/amicited/platform-connections/sync-status | List Platform Sync Statuses
*AmICitedPlatformConnectionsApi* | [**previewMetaCampaigns**](docs/AmICitedPlatformConnectionsApi.md#previewmetacampaigns) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaigns/preview | Preview Meta Campaigns
*AmICitedPlatformConnectionsApi* | [**reimportHistory**](docs/AmICitedPlatformConnectionsApi.md#reimporthistory) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/reimport-history | Reimport History
*AmICitedPlatformConnectionsApi* | [**retryImport**](docs/AmICitedPlatformConnectionsApi.md#retryimport) | **POST** /v2/amicited/platform-connections/domains/{domain_id}/{platform}/retry-import | Retry Import
*AmICitedPlatformConnectionsApi* | [**setMetaCampaignScope**](docs/AmICitedPlatformConnectionsApi.md#setmetacampaignscope) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/meta/campaign-scope | Set Meta Campaign Scope
*AmICitedPlatformConnectionsApi* | [**upsertDomainPlatformConnection**](docs/AmICitedPlatformConnectionsApi.md#upsertdomainplatformconnection) | **PUT** /v2/amicited/platform-connections/domains/{domain_id}/{platform} | Upsert Domain Platform Connection
*AmICitedPlatformReportsApi* | [**getPlatformReportPreviews**](docs/AmICitedPlatformReportsApi.md#getplatformreportpreviews) | **GET** /v2/amicited/platform-report-previews | Get Platform Report Previews
*AmICitedPromptSuggestionsApi* | [**deleteAmicitedPromptSuggestion**](docs/AmICitedPromptSuggestionsApi.md#deleteamicitedpromptsuggestion) | **DELETE** /v2/amicited/domains/{domain_id}/prompt-suggestions/{suggestion_id} | Delete Amicited Prompt Suggestion
*AmICitedPromptSuggestionsApi* | [**listAmicitedPromptSuggestions**](docs/AmICitedPromptSuggestionsApi.md#listamicitedpromptsuggestions) | **GET** /v2/amicited/prompt-suggestions | List Amicited Prompt Suggestions
*AmICitedPromptSuggestionsApi* | [**recordAmicitedPromptSuggestion**](docs/AmICitedPromptSuggestionsApi.md#recordamicitedpromptsuggestion) | **POST** /v2/amicited/prompt-suggestions/record | Record Amicited Prompt Suggestion
*AmICitedPromptsApi* | [**analyzeAmicitedPromptCoverageOwner**](docs/AmICitedPromptsApi.md#analyzeamicitedpromptcoverageowner) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/analyze-owner | Analyze Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**clearAmicitedPromptCoverageOwner**](docs/AmICitedPromptsApi.md#clearamicitedpromptcoverageowner) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Clear Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**createAmicitedPrompt**](docs/AmICitedPromptsApi.md#createamicitedprompt) | **POST** /v2/amicited/prompts/ | Create Amicited Prompt
*AmICitedPromptsApi* | [**createAmicitedPromptsBulk**](docs/AmICitedPromptsApi.md#createamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk | Create Amicited Prompts Bulk
*AmICitedPromptsApi* | [**deleteAmicitedPrompt**](docs/AmICitedPromptsApi.md#deleteamicitedprompt) | **DELETE** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Delete Amicited Prompt
*AmICitedPromptsApi* | [**deleteAmicitedPromptsBulk**](docs/AmICitedPromptsApi.md#deleteamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-delete | Delete Amicited Prompts Bulk
*AmICitedPromptsApi* | [**exportAmicitedPrompt**](docs/AmICitedPromptsApi.md#exportamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/export | Export Amicited Prompt
*AmICitedPromptsApi* | [**generateAmicitedPromptFanout**](docs/AmICitedPromptsApi.md#generateamicitedpromptfanout) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/generate | Generate Amicited Prompt Fanout
*AmICitedPromptsApi* | [**generateAmicitedPromptsFromUrl**](docs/AmICitedPromptsApi.md#generateamicitedpromptsfromurl) | **POST** /v2/amicited/prompts/generate-from-url | Generate Amicited Prompts From Url
*AmICitedPromptsApi* | [**getAmicitedPrompt**](docs/AmICitedPromptsApi.md#getamicitedprompt) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Get Amicited Prompt
*AmICitedPromptsApi* | [**getAmicitedPromptCoverage**](docs/AmICitedPromptsApi.md#getamicitedpromptcoverage) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage | Get Amicited Prompt Coverage
*AmICitedPromptsApi* | [**getAmicitedPromptFanout**](docs/AmICitedPromptsApi.md#getamicitedpromptfanout) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out | Get Amicited Prompt Fanout
*AmICitedPromptsApi* | [**getAmicitedPromptFanoutHistory**](docs/AmICitedPromptsApi.md#getamicitedpromptfanouthistory) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/fan-out/history | Get Amicited Prompt Fanout History
*AmICitedPromptsApi* | [**getAmicitedPromptMonitoringForecast**](docs/AmICitedPromptsApi.md#getamicitedpromptmonitoringforecast) | **GET** /v2/amicited/prompts/monitoring/forecast | Get Amicited Prompt Monitoring Forecast
*AmICitedPromptsApi* | [**getAmicitedPromptsCsvExportStatus**](docs/AmICitedPromptsApi.md#getamicitedpromptscsvexportstatus) | **GET** /v2/amicited/prompts/export-csv/{task_id} | Get Amicited Prompts Csv Export Status
*AmICitedPromptsApi* | [**listAmicitedPromptArticles**](docs/AmICitedPromptsApi.md#listamicitedpromptarticles) | **GET** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/articles | List Amicited Prompt Articles
*AmICitedPromptsApi* | [**listAmicitedPromptFanoutSuggestions**](docs/AmICitedPromptsApi.md#listamicitedpromptfanoutsuggestions) | **GET** /v2/amicited/domains/{domain_id}/prompts/fan-out-suggestions | List Amicited Prompt Fanout Suggestions
*AmICitedPromptsApi* | [**listAmicitedPrompts**](docs/AmICitedPromptsApi.md#listamicitedprompts) | **GET** /v2/amicited/prompts/ | List Amicited Prompts
*AmICitedPromptsApi* | [**listAmicitedProviders**](docs/AmICitedPromptsApi.md#listamicitedproviders) | **GET** /v2/amicited/prompts/providers | List Amicited Providers
*AmICitedPromptsApi* | [**lookupAmicitedPrompts**](docs/AmICitedPromptsApi.md#lookupamicitedprompts) | **POST** /v2/amicited/prompts/bulk-lookup | Lookup Amicited Prompts
*AmICitedPromptsApi* | [**previewAmicitedPromptMonitoringChange**](docs/AmICitedPromptsApi.md#previewamicitedpromptmonitoringchange) | **POST** /v2/amicited/prompts/monitoring/forecast | Preview Amicited Prompt Monitoring Change
*AmICitedPromptsApi* | [**recomputeAmicitedPromptCoverage**](docs/AmICitedPromptsApi.md#recomputeamicitedpromptcoverage) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/recompute | Recompute Amicited Prompt Coverage
*AmICitedPromptsApi* | [**reprocessAmicitedPrompt**](docs/AmICitedPromptsApi.md#reprocessamicitedprompt) | **POST** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/reprocess | Reprocess Amicited Prompt
*AmICitedPromptsApi* | [**reprocessAmicitedPromptsBulk**](docs/AmICitedPromptsApi.md#reprocessamicitedpromptsbulk) | **POST** /v2/amicited/prompts/bulk-reprocess | Reprocess Amicited Prompts Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptCoverageOwner**](docs/AmICitedPromptsApi.md#setamicitedpromptcoverageowner) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id}/coverage/owner | Set Amicited Prompt Coverage Owner
*AmICitedPromptsApi* | [**setAmicitedPromptsCountryBulk**](docs/AmICitedPromptsApi.md#setamicitedpromptscountrybulk) | **POST** /v2/amicited/prompts/bulk-country | Set Amicited Prompts Country Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsProvidersBulk**](docs/AmICitedPromptsApi.md#setamicitedpromptsprovidersbulk) | **POST** /v2/amicited/prompts/bulk-providers | Set Amicited Prompts Providers Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsScheduleBulk**](docs/AmICitedPromptsApi.md#setamicitedpromptsschedulebulk) | **POST** /v2/amicited/prompts/bulk-schedule | Set Amicited Prompts Schedule Bulk
*AmICitedPromptsApi* | [**setAmicitedPromptsTagBulk**](docs/AmICitedPromptsApi.md#setamicitedpromptstagbulk) | **POST** /v2/amicited/prompts/bulk-tag | Set Amicited Prompts Tag Bulk
*AmICitedPromptsApi* | [**startAmicitedPromptsCsvExport**](docs/AmICitedPromptsApi.md#startamicitedpromptscsvexport) | **POST** /v2/amicited/prompts/export-csv | Start Amicited Prompts Csv Export
*AmICitedPromptsApi* | [**updateAmicitedPrompt**](docs/AmICitedPromptsApi.md#updateamicitedprompt) | **PUT** /v2/amicited/domains/{domain_id}/prompts/{prompt_id} | Update Amicited Prompt
*AmICitedPublicArticlesApi* | [**getAmicitedPublicArticle**](docs/AmICitedPublicArticlesApi.md#getamicitedpublicarticle) | **GET** /v2/amicited/public-articles/{public_share_id} | Get Amicited Public Article
*AmICitedPublicStatusApi* | [**confirmStatusPageSubscription**](docs/AmICitedPublicStatusApi.md#confirmstatuspagesubscription) | **GET** /v2/public/amicited/status/confirm/{confirm_token} | Confirm Status Page Subscription
*AmICitedPublicStatusApi* | [**getPublicStatusPage**](docs/AmICitedPublicStatusApi.md#getpublicstatuspage) | **GET** /v2/public/amicited/status/{slug} | Get Public Status Page
*AmICitedPublicStatusApi* | [**subscribePublicStatusPage**](docs/AmICitedPublicStatusApi.md#subscribepublicstatuspage) | **POST** /v2/public/amicited/status/{slug}/subscribe | Subscribe Public Status Page
*AmICitedPublicStatusApi* | [**unsubscribeStatusPageConfirm**](docs/AmICitedPublicStatusApi.md#unsubscribestatuspageconfirm) | **GET** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Confirm
*AmICitedPublicStatusApi* | [**unsubscribeStatusPageSubscription**](docs/AmICitedPublicStatusApi.md#unsubscribestatuspagesubscription) | **POST** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Subscription
*AmICitedRankingsApi* | [**getRankingsMeta**](docs/AmICitedRankingsApi.md#getrankingsmeta) | **GET** /v2/public/amicited/rankings/meta | Get Rankings Meta
*AmICitedRankingsApi* | [**getRankingsReport**](docs/AmICitedRankingsApi.md#getrankingsreport) | **GET** /v2/public/amicited/rankings/{week}/{report}/{engine}/{category}/{intent}/{period} | Get Rankings Report
*AmICitedReportSchedulesApi* | [**createReportSchedule**](docs/AmICitedReportSchedulesApi.md#createreportschedule) | **POST** /v2/amicited/report-schedules | Create Report Schedule
*AmICitedReportSchedulesApi* | [**deleteReportSchedule**](docs/AmICitedReportSchedulesApi.md#deletereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id} | Delete Report Schedule
*AmICitedReportSchedulesApi* | [**leaveReportSchedule**](docs/AmICitedReportSchedulesApi.md#leavereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id}/recipients/me | Leave Report Schedule
*AmICitedReportSchedulesApi* | [**listReceivedReportSchedules**](docs/AmICitedReportSchedulesApi.md#listreceivedreportschedules) | **GET** /v2/amicited/report-schedules/received | List Received Report Schedules
*AmICitedReportSchedulesApi* | [**listReportSchedules**](docs/AmICitedReportSchedulesApi.md#listreportschedules) | **GET** /v2/amicited/report-schedules | List Report Schedules
*AmICitedReportSchedulesApi* | [**sendReportScheduleNow**](docs/AmICitedReportSchedulesApi.md#sendreportschedulenow) | **POST** /v2/amicited/report-schedules/{schedule_id}/send | Send Report Schedule Now
*AmICitedReportSchedulesApi* | [**updateReportSchedule**](docs/AmICitedReportSchedulesApi.md#updatereportschedule) | **PATCH** /v2/amicited/report-schedules/{schedule_id} | Update Report Schedule
*AmICitedReportsApi* | [**getAuthority**](docs/AmICitedReportsApi.md#getauthority) | **GET** /v2/amicited/reports/authority | Get Authority
*AmICitedReportsApi* | [**getAuthorityCorrelation**](docs/AmICitedReportsApi.md#getauthoritycorrelation) | **GET** /v2/amicited/reports/authority-correlation | Get Authority Correlation
*AmICitedReportsApi* | [**getAuthorityPositions**](docs/AmICitedReportsApi.md#getauthoritypositions) | **GET** /v2/amicited/reports/authority-correlation/positions | Get Authority Positions
*AmICitedReportsApi* | [**getCannibalizationQueries**](docs/AmICitedReportsApi.md#getcannibalizationqueries) | **GET** /v2/amicited/reports/cannibalization/queries | Get Cannibalization Queries
*AmICitedReportsApi* | [**getCannibalizationQuery**](docs/AmICitedReportsApi.md#getcannibalizationquery) | **GET** /v2/amicited/reports/cannibalization/query | Get Cannibalization Query
*AmICitedReportsApi* | [**getCannibalizationTrend**](docs/AmICitedReportsApi.md#getcannibalizationtrend) | **GET** /v2/amicited/reports/cannibalization/trend | Get Cannibalization Trend
*AmICitedReportsApi* | [**getCompetitorSitemapStructure**](docs/AmICitedReportsApi.md#getcompetitorsitemapstructure) | **GET** /v2/amicited/reports/competitor-sitemaps/structure | Get Competitor Sitemap Structure
*AmICitedReportsApi* | [**getCompetitorSitemapVelocity**](docs/AmICitedReportsApi.md#getcompetitorsitemapvelocity) | **GET** /v2/amicited/reports/competitor-sitemaps/velocity | Get Competitor Sitemap Velocity
*AmICitedReportsApi* | [**getCompetitorSitemapVocabulary**](docs/AmICitedReportsApi.md#getcompetitorsitemapvocabulary) | **GET** /v2/amicited/reports/competitor-sitemaps/vocabulary | Get Competitor Sitemap Vocabulary
*AmICitedReportsApi* | [**getContentChangeKeywords**](docs/AmICitedReportsApi.md#getcontentchangekeywords) | **GET** /v2/amicited/reports/content-changes/keywords | Get Content Change Keywords
*AmICitedReportsApi* | [**getContentChanges**](docs/AmICitedReportsApi.md#getcontentchanges) | **GET** /v2/amicited/reports/content-changes | Get Content Changes
*AmICitedReportsApi* | [**getContentKeywordPagePairs**](docs/AmICitedReportsApi.md#getcontentkeywordpagepairs) | **GET** /v2/amicited/reports/content-keyword-page-pairs | Get Content Keyword Page Pairs
*AmICitedReportsApi* | [**getCtrGap**](docs/AmICitedReportsApi.md#getctrgap) | **GET** /v2/amicited/reports/ctr-gap | Get Ctr Gap
*AmICitedReportsApi* | [**getIndexBloat**](docs/AmICitedReportsApi.md#getindexbloat) | **GET** /v2/amicited/reports/index-bloat | Get Index Bloat
*AmICitedReportsApi* | [**getIndexBloatZeroImpressionsTimeline**](docs/AmICitedReportsApi.md#getindexbloatzeroimpressionstimeline) | **GET** /v2/amicited/reports/index-bloat/zero-impressions-timeline | Get Index Bloat Zero Impressions Timeline
*AmICitedReportsApi* | [**getIntentSeries**](docs/AmICitedReportsApi.md#getintentseries) | **GET** /v2/amicited/reports/intent-series | Get Intent Series
*AmICitedReportsApi* | [**getInverseGap**](docs/AmICitedReportsApi.md#getinversegap) | **GET** /v2/amicited/reports/citation-gap/inverse | Get Inverse Gap
*AmICitedReportsApi* | [**getInverseGapPrompts**](docs/AmICitedReportsApi.md#getinversegapprompts) | **GET** /v2/amicited/reports/citation-gap/inverse/prompts | Get Inverse Gap Prompts
*AmICitedReportsApi* | [**getInvisibleWinners**](docs/AmICitedReportsApi.md#getinvisiblewinners) | **GET** /v2/amicited/reports/citation-gap/invisible-winners | Get Invisible Winners
*AmICitedReportsApi* | [**getKeywordPagePairs**](docs/AmICitedReportsApi.md#getkeywordpagepairs) | **GET** /v2/amicited/reports/keyword-page-pairs | Get Keyword Page Pairs
*AmICitedReportsApi* | [**getNgrams**](docs/AmICitedReportsApi.md#getngrams) | **GET** /v2/amicited/reports/ngrams | Get Ngrams
*AmICitedReportsApi* | [**getOpportunitiesOverview**](docs/AmICitedReportsApi.md#getopportunitiesoverview) | **GET** /v2/amicited/reports/opportunities-overview | Get Opportunities Overview
*AmICitedReportsApi* | [**getPageFamilyHealth**](docs/AmICitedReportsApi.md#getpagefamilyhealth) | **GET** /v2/amicited/reports/page-families/health | Get Page Family Health
*AmICitedReportsApi* | [**getPageFamilyMarketRollup**](docs/AmICitedReportsApi.md#getpagefamilymarketrollup) | **GET** /v2/amicited/reports/page-families/market-rollup | Get Page Family Market Rollup
*AmICitedReportsApi* | [**getPageFamilyRelationTimeline**](docs/AmICitedReportsApi.md#getpagefamilyrelationtimeline) | **GET** /v2/amicited/reports/page-families/timeline | Get Page Family Relation Timeline
*AmICitedReportsApi* | [**getPageFamilyTraffic**](docs/AmICitedReportsApi.md#getpagefamilytraffic) | **GET** /v2/amicited/reports/page-families/traffic | Get Page Family Traffic
*AmICitedReportsApi* | [**getPageFamilyTranslationGaps**](docs/AmICitedReportsApi.md#getpagefamilytranslationgaps) | **GET** /v2/amicited/reports/page-families/translation-gaps | Get Page Family Translation Gaps
*AmICitedReportsApi* | [**getPaidGaps**](docs/AmICitedReportsApi.md#getpaidgaps) | **GET** /v2/amicited/reports/paid-gaps | Get Paid Gaps
*AmICitedReportsApi* | [**getPaidKeywordPagePairs**](docs/AmICitedReportsApi.md#getpaidkeywordpagepairs) | **GET** /v2/amicited/reports/paid-keyword-page-pairs | Get Paid Keyword Page Pairs
*AmICitedReportsApi* | [**getPositionMoverCauses**](docs/AmICitedReportsApi.md#getpositionmovercauses) | **GET** /v2/amicited/reports/position-movers/causes | Get Position Mover Causes
*AmICitedReportsApi* | [**getPositionMoverCounts**](docs/AmICitedReportsApi.md#getpositionmovercounts) | **GET** /v2/amicited/reports/position-movers/counts | Get Position Mover Counts
*AmICitedReportsApi* | [**getPositionMoverCrossing**](docs/AmICitedReportsApi.md#getpositionmovercrossing) | **GET** /v2/amicited/reports/position-movers/segments/crossing | Get Position Mover Crossing
*AmICitedReportsApi* | [**getPositionMoverDailyCounts**](docs/AmICitedReportsApi.md#getpositionmoverdailycounts) | **GET** /v2/amicited/reports/position-movers/daily-counts | Get Position Mover Daily Counts
*AmICitedReportsApi* | [**getPositionMoverSegments**](docs/AmICitedReportsApi.md#getpositionmoversegments) | **GET** /v2/amicited/reports/position-movers/segments | Get Position Mover Segments
*AmICitedReportsApi* | [**getPositionMovers**](docs/AmICitedReportsApi.md#getpositionmovers) | **GET** /v2/amicited/reports/position-movers | Get Position Movers
*AmICitedReportsApi* | [**getQuadrant**](docs/AmICitedReportsApi.md#getquadrant) | **GET** /v2/amicited/reports/quadrant | Get Quadrant
*AmICitedReportsApi* | [**getQueryCoverage**](docs/AmICitedReportsApi.md#getquerycoverage) | **GET** /v2/amicited/reports/query-coverage | Get Query Coverage
*AmICitedReportsApi* | [**getQueryCoverageSummary**](docs/AmICitedReportsApi.md#getquerycoveragesummary) | **GET** /v2/amicited/reports/query-coverage/summary | Get Query Coverage Summary
*AmICitedReportsApi* | [**getShareOfSearch**](docs/AmICitedReportsApi.md#getshareofsearch) | **GET** /v2/amicited/reports/share-of-search | Get Share Of Search
*AmICitedReportsApi* | [**getSiteOperators**](docs/AmICitedReportsApi.md#getsiteoperators) | **GET** /v2/amicited/reports/site-operators | Get Site Operators
*AmICitedReportsApi* | [**getStrikingDistance**](docs/AmICitedReportsApi.md#getstrikingdistance) | **GET** /v2/amicited/reports/striking-distance | Get Striking Distance
*AmICitedReportsApi* | [**getTrafficSeries**](docs/AmICitedReportsApi.md#gettrafficseries) | **GET** /v2/amicited/reports/traffic-series | Get Traffic Series
*AmICitedReportsApi* | [**getTrafficSources**](docs/AmICitedReportsApi.md#gettrafficsources) | **GET** /v2/amicited/reports/traffic-sources | Get Traffic Sources
*AmICitedReportsApi* | [**getUnifiedPages**](docs/AmICitedReportsApi.md#getunifiedpages) | **GET** /v2/amicited/reports/pages | Get Unified Pages
*AmICitedScheduledPromptsApi* | [**createScheduledPrompt**](docs/AmICitedScheduledPromptsApi.md#createscheduledprompt) | **POST** /v2/amicited/scheduled-prompts | Create Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**deleteScheduledPrompt**](docs/AmICitedScheduledPromptsApi.md#deletescheduledprompt) | **DELETE** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Delete Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**getScheduledPrompt**](docs/AmICitedScheduledPromptsApi.md#getscheduledprompt) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Get Scheduled Prompt
*AmICitedScheduledPromptsApi* | [**getScheduledPromptCalendar**](docs/AmICitedScheduledPromptsApi.md#getscheduledpromptcalendar) | **GET** /v2/amicited/scheduled-prompts/calendar | Get Scheduled Prompt Calendar
*AmICitedScheduledPromptsApi* | [**listScheduledPromptRuns**](docs/AmICitedScheduledPromptsApi.md#listscheduledpromptruns) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/runs | List Scheduled Prompt Runs
*AmICitedScheduledPromptsApi* | [**listScheduledPrompts**](docs/AmICitedScheduledPromptsApi.md#listscheduledprompts) | **GET** /v2/amicited/scheduled-prompts | List Scheduled Prompts
*AmICitedScheduledPromptsApi* | [**runScheduledPromptNow**](docs/AmICitedScheduledPromptsApi.md#runscheduledpromptnow) | **POST** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/run | Run Scheduled Prompt Now
*AmICitedScheduledPromptsApi* | [**updateScheduledPrompt**](docs/AmICitedScheduledPromptsApi.md#updatescheduledprompt) | **PATCH** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Update Scheduled Prompt
*AmICitedSentimentApi* | [**getSentiment**](docs/AmICitedSentimentApi.md#getsentiment) | **GET** /v2/amicited/analytics/sentiment | Get Sentiment
*AmICitedSentimentApi* | [**getSentimentAnswer**](docs/AmICitedSentimentApi.md#getsentimentanswer) | **GET** /v2/amicited/analytics/sentiment/answer | Get Sentiment Answer
*AmICitedSentimentApi* | [**getSentimentMentions**](docs/AmICitedSentimentApi.md#getsentimentmentions) | **GET** /v2/amicited/analytics/sentiment/mentions | Get Sentiment Mentions
*AmICitedSiteAuditApi* | [**confirmSiteAudit**](docs/AmICitedSiteAuditApi.md#confirmsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs | Confirm Site Audit
*AmICitedSiteAuditApi* | [**createLighthouseReport**](docs/AmICitedSiteAuditApi.md#createlighthousereport) | **POST** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | Create Lighthouse Report
*AmICitedSiteAuditApi* | [**createSiteAuditSitemapDiscovery**](docs/AmICitedSiteAuditApi.md#createsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries | Create Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**exportSiteAuditRuleLinks**](docs/AmICitedSiteAuditApi.md#exportsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links/export | Export Site Audit Rule Links
*AmICitedSiteAuditApi* | [**exportSiteAuditSignalPages**](docs/AmICitedSiteAuditApi.md#exportsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages/export | Export Site Audit Signal Pages
*AmICitedSiteAuditApi* | [**getLighthouseReport**](docs/AmICitedSiteAuditApi.md#getlighthousereport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports/{report_id} | Get Lighthouse Report
*AmICitedSiteAuditApi* | [**getSiteAuditAnchorAlignment**](docs/AmICitedSiteAuditApi.md#getsiteauditanchoralignment) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-alignment | Get Site Audit Anchor Alignment
*AmICitedSiteAuditApi* | [**getSiteAuditAnchorTexts**](docs/AmICitedSiteAuditApi.md#getsiteauditanchortexts) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-texts | Get Site Audit Anchor Texts
*AmICitedSiteAuditApi* | [**getSiteAuditInternalLinks**](docs/AmICitedSiteAuditApi.md#getsiteauditinternallinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/internal-links | Get Site Audit Internal Links
*AmICitedSiteAuditApi* | [**getSiteAuditLiveResults**](docs/AmICitedSiteAuditApi.md#getsiteauditliveresults) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/live | Get Site Audit Live Results
*AmICitedSiteAuditApi* | [**getSiteAuditOverview**](docs/AmICitedSiteAuditApi.md#getsiteauditoverview) | **GET** /v2/amicited/domains/{domain_id}/site-audit/overview | Get Site Audit Overview
*AmICitedSiteAuditApi* | [**getSiteAuditResponseTimes**](docs/AmICitedSiteAuditApi.md#getsiteauditresponsetimes) | **GET** /v2/amicited/domains/{domain_id}/site-audit/response-times | Get Site Audit Response Times
*AmICitedSiteAuditApi* | [**getSiteAuditRuleLinkDrift**](docs/AmICitedSiteAuditApi.md#getsiteauditrulelinkdrift) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-link-drift | Get Site Audit Rule Link Drift
*AmICitedSiteAuditApi* | [**getSiteAuditRun**](docs/AmICitedSiteAuditApi.md#getsiteauditrun) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id} | Get Site Audit Run
*AmICitedSiteAuditApi* | [**getSiteAuditSignalCorrelations**](docs/AmICitedSiteAuditApi.md#getsiteauditsignalcorrelations) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-correlations | Get Site Audit Signal Correlations
*AmICitedSiteAuditApi* | [**getSiteAuditSignalPages**](docs/AmICitedSiteAuditApi.md#getsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages | Get Site Audit Signal Pages
*AmICitedSiteAuditApi* | [**getSiteAuditSitemapDiscovery**](docs/AmICitedSiteAuditApi.md#getsiteauditsitemapdiscovery) | **GET** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id} | Get Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**getSiteAuditVocabulary**](docs/AmICitedSiteAuditApi.md#getsiteauditvocabulary) | **GET** /v2/amicited/domains/{domain_id}/site-audit/vocabulary | Get Site Audit Vocabulary
*AmICitedSiteAuditApi* | [**listLighthouseReports**](docs/AmICitedSiteAuditApi.md#listlighthousereports) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | List Lighthouse Reports
*AmICitedSiteAuditApi* | [**listSiteAuditIssues**](docs/AmICitedSiteAuditApi.md#listsiteauditissues) | **GET** /v2/amicited/domains/{domain_id}/site-audit/issues | List Site Audit Issues
*AmICitedSiteAuditApi* | [**listSiteAuditOutboundDomains**](docs/AmICitedSiteAuditApi.md#listsiteauditoutbounddomains) | **GET** /v2/amicited/domains/{domain_id}/site-audit/outbound-domains | List Site Audit Outbound Domains
*AmICitedSiteAuditApi* | [**listSiteAuditPageLinks**](docs/AmICitedSiteAuditApi.md#listsiteauditpagelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/links | List Site Audit Page Links
*AmICitedSiteAuditApi* | [**listSiteAuditPages**](docs/AmICitedSiteAuditApi.md#listsiteauditpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/pages | List Site Audit Pages
*AmICitedSiteAuditApi* | [**listSiteAuditRuleLinks**](docs/AmICitedSiteAuditApi.md#listsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links | List Site Audit Rule Links
*AmICitedSiteAuditApi* | [**listSiteAuditRuns**](docs/AmICitedSiteAuditApi.md#listsiteauditruns) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs | List Site Audit Runs
*AmICitedSiteAuditApi* | [**quoteSiteAudit**](docs/AmICitedSiteAuditApi.md#quotesiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/quotes | Quote Site Audit
*AmICitedSiteAuditApi* | [**readSiteAuditSitemapDiscovery**](docs/AmICitedSiteAuditApi.md#readsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id}/read | Read Site Audit Sitemap Discovery
*AmICitedSiteAuditApi* | [**runSiteAuditNow**](docs/AmICitedSiteAuditApi.md#runsiteauditnow) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/run-now | Run Site Audit Now
*AmICitedSiteAuditApi* | [**stopSiteAudit**](docs/AmICitedSiteAuditApi.md#stopsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/stop | Stop Site Audit
*AmICitedSiteAuditAnchorSearchApi* | [**getAnchorSearchAnalysis**](docs/AmICitedSiteAuditAnchorSearchApi.md#getanchorsearchanalysis) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses/{analysis_id} | Get Anchor Search Analysis
*AmICitedSiteAuditAnchorSearchApi* | [**getSiteAuditAnchorSearchReport**](docs/AmICitedSiteAuditAnchorSearchApi.md#getsiteauditanchorsearchreport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-report | Get Site Audit Anchor Search Report
*AmICitedSiteAuditAnchorSearchApi* | [**startAnchorSearchAnalysis**](docs/AmICitedSiteAuditAnchorSearchApi.md#startanchorsearchanalysis) | **POST** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses | Start Anchor Search Analysis
*AmICitedSitemapFreshnessApi* | [**getFreshnessChanges**](docs/AmICitedSitemapFreshnessApi.md#getfreshnesschanges) | **GET** /v2/amicited/domains/{domain_id}/freshness/changes | Get Freshness Changes
*AmICitedSitemapFreshnessApi* | [**getFreshnessDirectories**](docs/AmICitedSitemapFreshnessApi.md#getfreshnessdirectories) | **GET** /v2/amicited/domains/{domain_id}/freshness/directories | Get Freshness Directories
*AmICitedSitemapFreshnessApi* | [**getFreshnessHosts**](docs/AmICitedSitemapFreshnessApi.md#getfreshnesshosts) | **GET** /v2/amicited/domains/{domain_id}/freshness/hosts | Get Freshness Hosts
*AmICitedSitemapFreshnessApi* | [**getFreshnessOrganicPositionImpact**](docs/AmICitedSitemapFreshnessApi.md#getfreshnessorganicpositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/organic-position-impact | Get Freshness Organic Position Impact
*AmICitedSitemapFreshnessApi* | [**getFreshnessPositionImpact**](docs/AmICitedSitemapFreshnessApi.md#getfreshnesspositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/position-impact | Get Freshness Position Impact
*AmICitedSitemapFreshnessApi* | [**getFreshnessTimeline**](docs/AmICitedSitemapFreshnessApi.md#getfreshnesstimeline) | **GET** /v2/amicited/domains/{domain_id}/freshness/timeline | Get Freshness Timeline
*AmICitedSitemapFreshnessApi* | [**recheckFreshnessHost**](docs/AmICitedSitemapFreshnessApi.md#recheckfreshnesshost) | **POST** /v2/amicited/domains/{domain_id}/freshness/recheck | Recheck Freshness Host
*AmICitedSourcesApi* | [**listAmicitedSources**](docs/AmICitedSourcesApi.md#listamicitedsources) | **GET** /v2/amicited/sources | List Amicited Sources
*AmICitedSourcesApi* | [**listTopCitedDomains**](docs/AmICitedSourcesApi.md#listtopciteddomains) | **GET** /v2/amicited/sources/top-domains | List Top Cited Domains
*AmICitedSourcesApi* | [**searchCitedHosts**](docs/AmICitedSourcesApi.md#searchcitedhosts) | **GET** /v2/amicited/sources/hosts | Search Cited Hosts
*AmICitedStatusPagesApi* | [**createStatusPage**](docs/AmICitedStatusPagesApi.md#createstatuspage) | **POST** /v2/amicited/uptime/status-pages | Create Status Page
*AmICitedStatusPagesApi* | [**deleteStatusPage**](docs/AmICitedStatusPagesApi.md#deletestatuspage) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id} | Delete Status Page
*AmICitedStatusPagesApi* | [**deleteStatusPageSubscriber**](docs/AmICitedStatusPagesApi.md#deletestatuspagesubscriber) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers/{subscriber_id} | Delete Status Page Subscriber
*AmICitedStatusPagesApi* | [**getStatusPage**](docs/AmICitedStatusPagesApi.md#getstatuspage) | **GET** /v2/amicited/uptime/status-pages/{status_page_id} | Get Status Page
*AmICitedStatusPagesApi* | [**listStatusPageSubscribers**](docs/AmICitedStatusPagesApi.md#liststatuspagesubscribers) | **GET** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers | List Status Page Subscribers
*AmICitedStatusPagesApi* | [**listStatusPages**](docs/AmICitedStatusPagesApi.md#liststatuspages) | **GET** /v2/amicited/uptime/status-pages | List Status Pages
*AmICitedStatusPagesApi* | [**updateStatusPage**](docs/AmICitedStatusPagesApi.md#updatestatuspage) | **PATCH** /v2/amicited/uptime/status-pages/{status_page_id} | Update Status Page
*AmICitedTagsApi* | [**createAmicitedTag**](docs/AmICitedTagsApi.md#createamicitedtag) | **POST** /v2/amicited/tags | Create Amicited Tag
*AmICitedTagsApi* | [**deleteAmicitedTag**](docs/AmICitedTagsApi.md#deleteamicitedtag) | **DELETE** /v2/amicited/tags/{tag_id} | Delete Amicited Tag
*AmICitedTagsApi* | [**listAmicitedTags**](docs/AmICitedTagsApi.md#listamicitedtags) | **GET** /v2/amicited/tags | List Amicited Tags
*AmICitedTagsApi* | [**updateAmicitedTag**](docs/AmICitedTagsApi.md#updateamicitedtag) | **PUT** /v2/amicited/tags/{tag_id} | Update Amicited Tag
*AmICitedUptimeApi* | [**acknowledgeHeartbeatIncident**](docs/AmICitedUptimeApi.md#acknowledgeheartbeatincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id}/acknowledge | Acknowledge Heartbeat Incident
*AmICitedUptimeApi* | [**acknowledgeUptimeIncident**](docs/AmICitedUptimeApi.md#acknowledgeuptimeincident) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id}/acknowledge | Acknowledge Uptime Incident
*AmICitedUptimeApi* | [**createHeartbeatMonitor**](docs/AmICitedUptimeApi.md#createheartbeatmonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats | Create Heartbeat Monitor
*AmICitedUptimeApi* | [**createMaintenanceWindow**](docs/AmICitedUptimeApi.md#createmaintenancewindow) | **POST** /v2/amicited/uptime/maintenance-windows | Create Maintenance Window
*AmICitedUptimeApi* | [**createUptimeMonitor**](docs/AmICitedUptimeApi.md#createuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors | Create Uptime Monitor
*AmICitedUptimeApi* | [**deleteHeartbeatMonitor**](docs/AmICitedUptimeApi.md#deleteheartbeatmonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Delete Heartbeat Monitor
*AmICitedUptimeApi* | [**deleteMaintenanceWindow**](docs/AmICitedUptimeApi.md#deletemaintenancewindow) | **DELETE** /v2/amicited/uptime/maintenance-windows/{window_id} | Delete Maintenance Window
*AmICitedUptimeApi* | [**deleteUptimeMonitor**](docs/AmICitedUptimeApi.md#deleteuptimemonitor) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Delete Uptime Monitor
*AmICitedUptimeApi* | [**enableHeartbeatBadge**](docs/AmICitedUptimeApi.md#enableheartbeatbadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Enable Heartbeat Badge
*AmICitedUptimeApi* | [**enableUptimeBadge**](docs/AmICitedUptimeApi.md#enableuptimebadge) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Enable Uptime Badge
*AmICitedUptimeApi* | [**getDomainUptimeIncidents**](docs/AmICitedUptimeApi.md#getdomainuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/incidents | Get Domain Uptime Incidents
*AmICitedUptimeApi* | [**getHeartbeatDaily**](docs/AmICitedUptimeApi.md#getheartbeatdaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/daily | Get Heartbeat Daily
*AmICitedUptimeApi* | [**getHeartbeatIncidents**](docs/AmICitedUptimeApi.md#getheartbeatincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents | Get Heartbeat Incidents
*AmICitedUptimeApi* | [**getHeartbeatIntraday**](docs/AmICitedUptimeApi.md#getheartbeatintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/intraday | Get Heartbeat Intraday
*AmICitedUptimeApi* | [**getHeartbeatMonitor**](docs/AmICitedUptimeApi.md#getheartbeatmonitor) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Get Heartbeat Monitor
*AmICitedUptimeApi* | [**getPublicUptimeBadge**](docs/AmICitedUptimeApi.md#getpublicuptimebadge) | **GET** /v2/public/amicited/uptime/badge/{badge_token}.svg | Get Public Uptime Badge
*AmICitedUptimeApi* | [**getPublicUptimeChart24h**](docs/AmICitedUptimeApi.md#getpublicuptimechart24h) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-24h.svg | Get Public Uptime Chart 24H
*AmICitedUptimeApi* | [**getPublicUptimeChart90d**](docs/AmICitedUptimeApi.md#getpublicuptimechart90d) | **GET** /v2/public/amicited/uptime/badge/{badge_token}/chart-90d.svg | Get Public Uptime Chart 90D
*AmICitedUptimeApi* | [**getUptimeCheckCounts**](docs/AmICitedUptimeApi.md#getuptimecheckcounts) | **GET** /v2/amicited/domains/{domain_id}/uptime/check-counts | Get Uptime Check Counts
*AmICitedUptimeApi* | [**getUptimeDaily**](docs/AmICitedUptimeApi.md#getuptimedaily) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/daily | Get Uptime Daily
*AmICitedUptimeApi* | [**getUptimeIncidents**](docs/AmICitedUptimeApi.md#getuptimeincidents) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents | Get Uptime Incidents
*AmICitedUptimeApi* | [**getUptimeIntraday**](docs/AmICitedUptimeApi.md#getuptimeintraday) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/intraday | Get Uptime Intraday
*AmICitedUptimeApi* | [**getUptimeRecentChecks**](docs/AmICitedUptimeApi.md#getuptimerecentchecks) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/checks | Get Uptime Recent Checks
*AmICitedUptimeApi* | [**getUptimeSlaReport**](docs/AmICitedUptimeApi.md#getuptimeslareport) | **GET** /v2/amicited/uptime/sla-report | Get Uptime Sla Report
*AmICitedUptimeApi* | [**getUptimeSummary**](docs/AmICitedUptimeApi.md#getuptimesummary) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/summary | Get Uptime Summary
*AmICitedUptimeApi* | [**getUptimeTechnicalHealth**](docs/AmICitedUptimeApi.md#getuptimetechnicalhealth) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/health | Get Uptime Technical Health
*AmICitedUptimeApi* | [**getUptimeTimeseries**](docs/AmICitedUptimeApi.md#getuptimetimeseries) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/timeseries | Get Uptime Timeseries
*AmICitedUptimeApi* | [**heartbeatBadgeChart24h**](docs/AmICitedUptimeApi.md#heartbeatbadgechart24h) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-24h.svg | Heartbeat Badge Chart 24H
*AmICitedUptimeApi* | [**heartbeatBadgeChart90d**](docs/AmICitedUptimeApi.md#heartbeatbadgechart90d) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/chart-90d.svg | Heartbeat Badge Chart 90D
*AmICitedUptimeApi* | [**heartbeatBadgeWidget**](docs/AmICitedUptimeApi.md#heartbeatbadgewidget) | **GET** /v2/amicited/heartbeat/badge/{badge_token}/widget.svg | Heartbeat Badge Widget
*AmICitedUptimeApi* | [**heartbeatChart24h**](docs/AmICitedUptimeApi.md#heartbeatchart24h) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-24h.svg | Heartbeat Chart 24H
*AmICitedUptimeApi* | [**heartbeatChart90d**](docs/AmICitedUptimeApi.md#heartbeatchart90d) | **GET** /v2/amicited/heartbeat/{ping_token}/chart-90d.svg | Heartbeat Chart 90D
*AmICitedUptimeApi* | [**heartbeatPixel**](docs/AmICitedUptimeApi.md#heartbeatpixel) | **GET** /v2/amicited/heartbeat/{ping_token}/pixel.gif | Heartbeat Pixel
*AmICitedUptimeApi* | [**heartbeatWidget**](docs/AmICitedUptimeApi.md#heartbeatwidget) | **GET** /v2/amicited/heartbeat/{ping_token}/widget.svg | Heartbeat Widget
*AmICitedUptimeApi* | [**listHeartbeatMonitors**](docs/AmICitedUptimeApi.md#listheartbeatmonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/heartbeats | List Heartbeat Monitors
*AmICitedUptimeApi* | [**listMaintenanceWindows**](docs/AmICitedUptimeApi.md#listmaintenancewindows) | **GET** /v2/amicited/uptime/maintenance-windows | List Maintenance Windows
*AmICitedUptimeApi* | [**listUptimeMonitors**](docs/AmICitedUptimeApi.md#listuptimemonitors) | **GET** /v2/amicited/domains/{domain_id}/uptime/monitors | List Uptime Monitors
*AmICitedUptimeApi* | [**pauseUptimeMonitor**](docs/AmICitedUptimeApi.md#pauseuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/pause | Pause Uptime Monitor
*AmICitedUptimeApi* | [**pingHeartbeatGet**](docs/AmICitedUptimeApi.md#pingheartbeatget) | **GET** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Get
*AmICitedUptimeApi* | [**pingHeartbeatPost**](docs/AmICitedUptimeApi.md#pingheartbeatpost) | **POST** /v2/amicited/heartbeat/{ping_token} | Ping Heartbeat Post
*AmICitedUptimeApi* | [**resetHeartbeatToken**](docs/AmICitedUptimeApi.md#resetheartbeattoken) | **POST** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/reset-token | Reset Heartbeat Token
*AmICitedUptimeApi* | [**resumeUptimeMonitor**](docs/AmICitedUptimeApi.md#resumeuptimemonitor) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/resume | Resume Uptime Monitor
*AmICitedUptimeApi* | [**revokeHeartbeatBadge**](docs/AmICitedUptimeApi.md#revokeheartbeatbadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/badge | Revoke Heartbeat Badge
*AmICitedUptimeApi* | [**revokeUptimeBadge**](docs/AmICitedUptimeApi.md#revokeuptimebadge) | **DELETE** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/badge | Revoke Uptime Badge
*AmICitedUptimeApi* | [**setHeartbeatIncidentComment**](docs/AmICitedUptimeApi.md#setheartbeatincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id}/incidents/{incident_id} | Set Heartbeat Incident Comment
*AmICitedUptimeApi* | [**setUptimeIncidentComment**](docs/AmICitedUptimeApi.md#setuptimeincidentcomment) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/incidents/{incident_id} | Set Uptime Incident Comment
*AmICitedUptimeApi* | [**testUptimeAlertChannel**](docs/AmICitedUptimeApi.md#testuptimealertchannel) | **POST** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id}/alert-channels/test | Test Uptime Alert Channel
*AmICitedUptimeApi* | [**unsubscribeUptimeAlerts**](docs/AmICitedUptimeApi.md#unsubscribeuptimealerts) | **GET** /v2/amicited/uptime/unsubscribe | Unsubscribe Uptime Alerts
*AmICitedUptimeApi* | [**updateHeartbeatMonitor**](docs/AmICitedUptimeApi.md#updateheartbeatmonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/heartbeats/{heartbeat_id} | Update Heartbeat Monitor
*AmICitedUptimeApi* | [**updateMaintenanceWindow**](docs/AmICitedUptimeApi.md#updatemaintenancewindow) | **PATCH** /v2/amicited/uptime/maintenance-windows/{window_id} | Update Maintenance Window
*AmICitedUptimeApi* | [**updateUptimeMonitor**](docs/AmICitedUptimeApi.md#updateuptimemonitor) | **PATCH** /v2/amicited/domains/{domain_id}/uptime/monitors/{monitor_id} | Update Uptime Monitor
*AmICitedUsageApi* | [**getAmicitedUsage**](docs/AmICitedUsageApi.md#getamicitedusage) | **GET** /v2/amicited/usage | Get Amicited Usage
*AmICitedVisitorBehaviourApi* | [**getClarityOverview**](docs/AmICitedVisitorBehaviourApi.md#getclarityoverview) | **GET** /v2/amicited/ux-analytics/overview | Get Clarity Overview
*AmICitedVisitorBehaviourApi* | [**getClarityPageTrend**](docs/AmICitedVisitorBehaviourApi.md#getclaritypagetrend) | **GET** /v2/amicited/ux-analytics/page-trend | Get Clarity Page Trend
*AmICitedVisitorBehaviourApi* | [**getClarityPages**](docs/AmICitedVisitorBehaviourApi.md#getclaritypages) | **GET** /v2/amicited/ux-analytics/pages | Get Clarity Pages
*AmICitedWaterfallApi* | [**getClickWaterfall**](docs/AmICitedWaterfallApi.md#getclickwaterfall) | **GET** /v2/amicited/waterfall/clicks | Get Click Waterfall
*AmICitedWorkspaceOverviewApi* | [**getAmicitedWorkspaceOverview**](docs/AmICitedWorkspaceOverviewApi.md#getamicitedworkspaceoverview) | **GET** /v2/amicited/workspace-overview | Get Amicited Workspace Overview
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
*CreditsApi* | [**getCreditSettings**](docs/CreditsApi.md#getcreditsettings) | **GET** /v2/credits/settings | Get Credit Settings
*CreditsApi* | [**getDailyChartData**](docs/CreditsApi.md#getdailychartdata) | **POST** /v2/credits/daily/chart | Get Daily Chart Data
*CreditsApi* | [**getDailyFlowChartData**](docs/CreditsApi.md#getdailyflowchartdata) | **POST** /v2/credits/daily/flow_chart | Get Daily Flow Chart Data
*CreditsApi* | [**getWorkspaceCreditBalance**](docs/CreditsApi.md#getworkspacecreditbalance) | **GET** /v2/credits/workspace_balance | Get Workspace Credit Balance
*CreditsApi* | [**searchCreditTransactions**](docs/CreditsApi.md#searchcredittransactions) | **POST** /v2/credits/search | Search Credit Transactions
*CreditsApi* | [**searchDailyCreditTransactions**](docs/CreditsApi.md#searchdailycredittransactions) | **POST** /v2/credits/search_daily | Search Daily Credit Transactions
*CreditsApi* | [**updateAutoRecharge**](docs/CreditsApi.md#updateautorecharge) | **PUT** /v2/credits/auto-recharge | Update Auto Recharge
*CreditsApi* | [**updateCreditAlert**](docs/CreditsApi.md#updatecreditalert) | **PUT** /v2/credits/alert | Update Credit Alert
*CustomModelsApi* | [**bulkDeleteCustomModels**](docs/CustomModelsApi.md#bulkdeletecustommodels) | **POST** /v2/custom-models/delete | Bulk Delete Custom Models
*CustomModelsApi* | [**createCustomModel**](docs/CustomModelsApi.md#createcustommodel) | **POST** /v2/custom-models/create | Create Custom Model
*CustomModelsApi* | [**deleteCustomModel**](docs/CustomModelsApi.md#deletecustommodel) | **DELETE** /v2/custom-models/{custom_model_id} | Delete Custom Model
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
*EmailMarketingApi* | [**confirmMarketingUnsubscribe**](docs/EmailMarketingApi.md#confirmmarketingunsubscribe) | **GET** /v2/public/email-marketing/unsubscribe/{token} | Confirm Marketing Unsubscribe
*EmailMarketingApi* | [**getMarketingConsent**](docs/EmailMarketingApi.md#getmarketingconsent) | **GET** /v2/email-marketing/consent | Get Marketing Consent
*EmailMarketingApi* | [**importContactList**](docs/EmailMarketingApi.md#importcontactlist) | **POST** /v2/email-marketing/lists | Import Contact List
*EmailMarketingApi* | [**importMarketingOptOuts**](docs/EmailMarketingApi.md#importmarketingoptouts) | **POST** /v2/email-marketing/opt-outs | Import Marketing Opt Outs
*EmailMarketingApi* | [**launchSend**](docs/EmailMarketingApi.md#launchsend) | **POST** /v2/email-marketing/sends | Launch Send
*EmailMarketingApi* | [**listContactLists**](docs/EmailMarketingApi.md#listcontactlists) | **GET** /v2/email-marketing/lists | List Contact Lists
*EmailMarketingApi* | [**listSendDeliveries**](docs/EmailMarketingApi.md#listsenddeliveries) | **GET** /v2/email-marketing/sends/{send_id}/deliveries | List Send Deliveries
*EmailMarketingApi* | [**listSends**](docs/EmailMarketingApi.md#listsends) | **GET** /v2/email-marketing/sends | List Sends
*EmailMarketingApi* | [**previewSendAudience**](docs/EmailMarketingApi.md#previewsendaudience) | **POST** /v2/email-marketing/sends/preview | Preview Send Audience
*EmailMarketingApi* | [**setMarketingConsent**](docs/EmailMarketingApi.md#setmarketingconsent) | **PUT** /v2/email-marketing/consent | Set Marketing Consent
*EmailMarketingApi* | [**unsubscribeMarketing**](docs/EmailMarketingApi.md#unsubscribemarketing) | **POST** /v2/public/email-marketing/unsubscribe/{token} | Unsubscribe Marketing
*FineTuningsApi* | [**deleteFileFt**](docs/FineTuningsApi.md#deletefileft) | **DELETE** /v2/photo_ai/files/{file_key} | Delete File Ft
*FineTuningsApi* | [**generateImagePrompt**](docs/FineTuningsApi.md#generateimageprompt) | **POST** /v2/photo_ai/inference/images/generate-prompt | Generate Image Prompt
*FineTuningsApi* | [**generateImages**](docs/FineTuningsApi.md#generateimages) | **POST** /v2/photo_ai/inference/images | Generate Images
*FineTuningsApi* | [**getFileFt**](docs/FineTuningsApi.md#getfileft) | **GET** /v2/photo_ai/files/{file_key} | Get File Ft
*FineTuningsApi* | [**getInferenceResults**](docs/FineTuningsApi.md#getinferenceresults) | **GET** /v2/photo_ai/inference/results/{inference_id} | Get Inference Results
*FineTuningsApi* | [**handleReplicateInferenceWebhook**](docs/FineTuningsApi.md#handlereplicateinferencewebhook) | **POST** /v2/photo_ai/webhooks/replicate/inference | Handle Replicate Inference Webhook
*FineTuningsApi* | [**searchInferenceHistory**](docs/FineTuningsApi.md#searchinferencehistory) | **POST** /v2/photo_ai/inference/history | Search Inference History
*FineTuningsApi* | [**uploadGeneratedVideoToVimeo**](docs/FineTuningsApi.md#uploadgeneratedvideotovimeo) | **POST** /v2/photo_ai/inference/upload-to-vimeo | Upload Generated Video To Vimeo
*FineTuningsApi* | [**uploadImageFt**](docs/FineTuningsApi.md#uploadimageft) | **POST** /v2/photo_ai/files/{ft_type}/upload | Upload Image Ft
*FlowAssistantV3Api* | [**createV3FlowAssistantSession**](docs/FlowAssistantV3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*FlowAssistantV3Api* | [**invokeV3FlowAssistantResponse**](docs/FlowAssistantV3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*FlowAssistantV3Api* | [**pollUiElementAssistant**](docs/FlowAssistantV3Api.md#polluielementassistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant
*FlowAssistantV3Api* | [**pollV3FlowAssistantResponse**](docs/FlowAssistantV3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*FlowAssistantV3Api* | [**startUiElementAssistant**](docs/FlowAssistantV3Api.md#startuielementassistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant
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
*FlowBatchApi* | [**exportXlsx**](docs/FlowBatchApi.md#exportxlsx) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-xlsx | Export Xlsx
*FlowBatchApi* | [**exportXlsx_0**](docs/FlowBatchApi.md#exportxlsx_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-xlsx | Export Xlsx
*FlowBatchApi* | [**getBatchRun**](docs/FlowBatchApi.md#getbatchrun) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getBatchRun_0**](docs/FlowBatchApi.md#getbatchrun_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id} | Get Batch Run
*FlowBatchApi* | [**getExportCsvStatus**](docs/FlowBatchApi.md#getexportcsvstatus) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv/{task_id} | Get Export Csv Status
*FlowBatchApi* | [**getExportCsvStatus_0**](docs/FlowBatchApi.md#getexportcsvstatus_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv/{task_id} | Get Export Csv Status
*FlowBatchApi* | [**getExportZipStatus**](docs/FlowBatchApi.md#getexportzipstatus) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**getExportZipStatus_0**](docs/FlowBatchApi.md#getexportzipstatus_0) | **GET** /v2/flows/{flow_id}/batch/{batch_run_id}/export-zip/{task_id} | Get Export Zip Status
*FlowBatchApi* | [**importCsv**](docs/FlowBatchApi.md#importcsv) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**importCsv_0**](docs/FlowBatchApi.md#importcsv_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/import-csv | Import Csv
*FlowBatchApi* | [**listBatchRuns**](docs/FlowBatchApi.md#listbatchruns) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**listBatchRuns_0**](docs/FlowBatchApi.md#listbatchruns_0) | **GET** /v2/flows/{flow_id}/batch | List Batch Runs
*FlowBatchApi* | [**searchBatchRun**](docs/FlowBatchApi.md#searchbatchrun) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**searchBatchRun_0**](docs/FlowBatchApi.md#searchbatchrun_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/search | Search Batch Run
*FlowBatchApi* | [**startExportCsv**](docs/FlowBatchApi.md#startexportcsv) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Start Export Csv
*FlowBatchApi* | [**startExportCsv_0**](docs/FlowBatchApi.md#startexportcsv_0) | **POST** /v2/flows/{flow_id}/batch/{batch_run_id}/export-csv | Start Export Csv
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
*FlowSessionsApi* | [**applyImprovedPrompt**](docs/FlowSessionsApi.md#applyimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/apply | Apply Improved Prompt
*FlowSessionsApi* | [**deleteChatbotSessionView**](docs/FlowSessionsApi.md#deletechatbotsessionview) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View
*FlowSessionsApi* | [**getChartFeedback**](docs/FlowSessionsApi.md#getchartfeedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback
*FlowSessionsApi* | [**getChartSessionDuration**](docs/FlowSessionsApi.md#getchartsessionduration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration
*FlowSessionsApi* | [**getChatbotSessionView**](docs/FlowSessionsApi.md#getchatbotsessionview) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View
*FlowSessionsApi* | [**getChatbotSessionsCsvExportStatus**](docs/FlowSessionsApi.md#getchatbotsessionscsvexportstatus) | **GET** /v2/chatbots/sessions/search/export-csv/{task_id} | Get Chatbot Sessions Csv Export Status
*FlowSessionsApi* | [**getToolCallsChartFeedback**](docs/FlowSessionsApi.md#gettoolcallschartfeedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback
*FlowSessionsApi* | [**improvePromptFromHistory**](docs/FlowSessionsApi.md#improvepromptfromhistory) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt | Improve Prompt From History
*FlowSessionsApi* | [**pollImprovedPrompt**](docs/FlowSessionsApi.md#pollimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/status | Poll Improved Prompt
*FlowSessionsApi* | [**searchChatbotSessionsView**](docs/FlowSessionsApi.md#searchchatbotsessionsview) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View
*FlowSessionsApi* | [**searchFlowEvent**](docs/FlowSessionsApi.md#searchflowevent) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event
*FlowSessionsApi* | [**startChatbotSessionsCsvExport**](docs/FlowSessionsApi.md#startchatbotsessionscsvexport) | **POST** /v2/chatbots/sessions/search/export-csv | Start Chatbot Sessions Csv Export
*FlowSessionsApi* | [**updateChatbotSessionView**](docs/FlowSessionsApi.md#updatechatbotsessionview) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View
*FlowWebhooksApi* | [**executeThirdPartyWebhook**](docs/FlowWebhooksApi.md#executethirdpartywebhook) | **POST** /v2/flows/webhooks/third_party_integrations/{trigger_type} | Execute Third Party Webhook
*FlowWebhooksApi* | [**executeWebhook**](docs/FlowWebhooksApi.md#executewebhook) | **POST** /v2/flows/webhooks/{chatbot_id} | Execute Webhook
*FlowWebhooksApi* | [**executeWebhookFromFlow**](docs/FlowWebhooksApi.md#executewebhookfromflow) | **POST** /v2/flows/webhooks/from_flow/{flow_id} | Execute Webhook From Flow
*FlowWebhooksApi* | [**executeWebhookTriggerGet**](docs/FlowWebhooksApi.md#executewebhooktriggerget) | **GET** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Get
*FlowWebhooksApi* | [**executeWebhookTriggerPost**](docs/FlowWebhooksApi.md#executewebhooktriggerpost) | **POST** /v2/flows/webhooks/trigger/{webhook_id} | Execute Webhook Trigger Post
*FlowWebhooksApi* | [**getInstallationMetadata**](docs/FlowWebhooksApi.md#getinstallationmetadata) | **GET** /v2/flows/webhooks/third_party_integrations/installation_metadata | Get Installation Metadata
*FlowWebhooksApi* | [**listWebhookTriggerUrls**](docs/FlowWebhooksApi.md#listwebhooktriggerurls) | **GET** /v2/flows/webhooks/trigger_urls/{flow_id} | List Webhook Trigger Urls
*FlowWebhooksApi* | [**rotateWebhookTriggerUrl**](docs/FlowWebhooksApi.md#rotatewebhooktriggerurl) | **POST** /v2/flows/webhooks/trigger_urls/{flow_id}/rotate | Rotate Webhook Trigger Url
*FlowsApi* | [**bulkDeleteFlows**](docs/FlowsApi.md#bulkdeleteflows) | **POST** /v2/flows/delete | Bulk Delete Flows
*FlowsApi* | [**bulkUpdateFlows**](docs/FlowsApi.md#bulkupdateflows) | **POST** /v2/flows/update | Bulk Update Flows
*FlowsApi* | [**cancelFlowSessionV3**](docs/FlowsApi.md#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3
*FlowsApi* | [**createChatbotSessionV3**](docs/FlowsApi.md#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3
*FlowsApi* | [**createFlow**](docs/FlowsApi.md#createflow) | **POST** /v2/flows/create | Create Flow
*FlowsApi* | [**createFlowCategory**](docs/FlowsApi.md#createflowcategory) | **POST** /v2/flows/categories/create | Create Flow Category
*FlowsApi* | [**createFlowCron**](docs/FlowsApi.md#createflowcron) | **POST** /v2/flows/crons/create | Create Flow Cron
*FlowsApi* | [**createFlowSessionV3**](docs/FlowsApi.md#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3
*FlowsApi* | [**createMessageFeedbackV3**](docs/FlowsApi.md#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3
*FlowsApi* | [**deleteAttachmentV3**](docs/FlowsApi.md#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3
*FlowsApi* | [**deleteFlow**](docs/FlowsApi.md#deleteflow) | **DELETE** /v2/flows/{flow_id} | Delete Flow
*FlowsApi* | [**deleteFlowCategory**](docs/FlowsApi.md#deleteflowcategory) | **DELETE** /v2/flows/categories/{cat_id} | Delete Flow Category
*FlowsApi* | [**deleteFlowCron**](docs/FlowsApi.md#deleteflowcron) | **DELETE** /v2/flows/crons/{flow_id}/{cron_id} | Delete Flow Cron
*FlowsApi* | [**downloadAttachment**](docs/FlowsApi.md#downloadattachment) | **GET** /v2/flows/sessions/{session_id}/attachments/{file_id} | Download attachment
*FlowsApi* | [**executeFlowCron**](docs/FlowsApi.md#executeflowcron) | **POST** /v2/flows/crons/{flow_id}/{cron_id}/execute | Execute Flow Cron
*FlowsApi* | [**fireChatHookV3**](docs/FlowsApi.md#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3
*FlowsApi* | [**generateCommitMessage**](docs/FlowsApi.md#generatecommitmessage) | **POST** /v2/flows/{flow_id}/generate-commit-msg | Generate Commit Message
*FlowsApi* | [**get**](docs/FlowsApi.md#get) | **GET** /v2/flows/{flow_id} | Get
*FlowsApi* | [**getArtefactContentV3**](docs/FlowsApi.md#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content
*FlowsApi* | [**getAttachmentsV3**](docs/FlowsApi.md#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3
*FlowsApi* | [**getFlowVersionPromptChanges**](docs/FlowsApi.md#getflowversionpromptchanges) | **GET** /v2/flows/{flow_id}/version_history/{version_nr}/prompt_changes | Get Flow Version Prompt Changes
*FlowsApi* | [**getFlowVersions**](docs/FlowsApi.md#getflowversions) | **GET** /v2/flows/{flow_id}/version_history | Get Flow Versions
*FlowsApi* | [**getInvokedFlowResults**](docs/FlowsApi.md#getinvokedflowresults) | **GET** /v2/flows/{flow_id}/{task_id} | Get Invoked Flow Results
*FlowsApi* | [**getPublicFlow**](docs/FlowsApi.md#getpublicflow) | **GET** /v2/flows/public/{flow_id} | Get Public Flow
*FlowsApi* | [**getTriggerTypes**](docs/FlowsApi.md#gettriggertypes) | **POST** /v2/flows/{flow_id}/triggers | Get Trigger Types
*FlowsApi* | [**goBackV3**](docs/FlowsApi.md#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3
*FlowsApi* | [**invokeFlow**](docs/FlowsApi.md#invokeflow) | **POST** /v2/flows/{flow_id}/invoke | Invoke Flow
*FlowsApi* | [**invokeFlowResponseV3**](docs/FlowsApi.md#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3
*FlowsApi* | [**invokeFlowSingleton**](docs/FlowsApi.md#invokeflowsingleton) | **POST** /v2/flows/{flow_id}/invoke_singleton | Invoke Flow Singleton
*FlowsApi* | [**invokeFlowSync**](docs/FlowsApi.md#invokeflowsync) | **POST** /v2/flows/{flow_id}/invoke_sync | Invoke Flow Sync
*FlowsApi* | [**invokeSearchV3**](docs/FlowsApi.md#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3
*FlowsApi* | [**pollFlowResponseV3**](docs/FlowsApi.md#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3
*FlowsApi* | [**publishFlow**](docs/FlowsApi.md#publishflow) | **POST** /v2/flows/{flow_id}/publish | Publish Flow
*FlowsApi* | [**restoreFlowVersion**](docs/FlowsApi.md#restoreflowversion) | **POST** /v2/flows/{flow_id}/version_history/{branch}/restore | Restore Flow Version
*FlowsApi* | [**resumeHookV3**](docs/FlowsApi.md#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3
*FlowsApi* | [**search**](docs/FlowsApi.md#search) | **POST** /v2/flows/ | Search
*FlowsApi* | [**searchAll**](docs/FlowsApi.md#searchall) | **POST** /v2/flows/all | Search All
*FlowsApi* | [**searchFlowCategories**](docs/FlowsApi.md#searchflowcategories) | **POST** /v2/flows/categories/search | Search Flow Categories
*FlowsApi* | [**searchFlowCrons**](docs/FlowsApi.md#searchflowcrons) | **POST** /v2/flows/crons/search | Search Flow Crons
*FlowsApi* | [**updateFlow**](docs/FlowsApi.md#updateflow) | **PUT** /v2/flows/{flow_id} | Update Flow
*FlowsApi* | [**updateFlowCategory**](docs/FlowsApi.md#updateflowcategory) | **PUT** /v2/flows/categories/{cat_id} | Update Flow Category
*FlowsApi* | [**updateFlowCron**](docs/FlowsApi.md#updateflowcron) | **PUT** /v2/flows/crons/{flow_id}/{cron_id} | Update Flow Cron
*FlowsApi* | [**updateSessionVariablesV3**](docs/FlowsApi.md#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3
*FlowsApi* | [**uploadAttachmentsV3**](docs/FlowsApi.md#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3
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
*HubSpotApi* | [**getActors**](docs/HubSpotApi.md#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors
*ImagesApi* | [**convertImage**](docs/ImagesApi.md#convertimage) | **POST** /v2/images/convert | Convert Image
*ImagesApi* | [**getScreenshot**](docs/ImagesApi.md#getscreenshot) | **POST** /v2/images/screenshot | Get Screenshot
*ImagesApi* | [**optimizeImage**](docs/ImagesApi.md#optimizeimage) | **POST** /v2/images/optimize | Optimize Image
*InstagramApi* | [**getProfileInformation**](docs/InstagramApi.md#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information
*IntegrationsApi* | [**completeIntegrationCallback**](docs/IntegrationsApi.md#completeintegrationcallback) | **POST** /v2/integrations/{slug}/complete | Complete Integration Callback
*IntegrationsApi* | [**contentUpdated**](docs/IntegrationsApi.md#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
*IntegrationsApi* | [**createIntegration**](docs/IntegrationsApi.md#createintegration) | **POST** /v2/integrations/{slug}/integrate | Create Integration
*IntegrationsApi* | [**customerDataRequest**](docs/IntegrationsApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*IntegrationsApi* | [**customerRedact**](docs/IntegrationsApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*IntegrationsApi* | [**deleteIntegration**](docs/IntegrationsApi.md#deleteintegration) | **DELETE** /v2/integrations/{slug}/{integration_id} | Delete Integration
*IntegrationsApi* | [**deleteJiraWebhook**](docs/IntegrationsApi.md#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook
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
*IntegrationsApi* | [**integrationAuthorize**](docs/IntegrationsApi.md#integrationauthorize) | **GET** /v2/integrations/{slug}/authorize | Integration Authorize
*IntegrationsApi* | [**integrationCallback**](docs/IntegrationsApi.md#integrationcallback) | **GET** /v2/integrations/{slug}/callback | Integration Callback
*IntegrationsApi* | [**listJiraWebhooks**](docs/IntegrationsApi.md#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks
*IntegrationsApi* | [**listProductFruitsKbCategories**](docs/IntegrationsApi.md#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
*IntegrationsApi* | [**listProductFruitsKbLanguages**](docs/IntegrationsApi.md#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages
*IntegrationsApi* | [**listZendeskKbCategories**](docs/IntegrationsApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*IntegrationsApi* | [**listZendeskKbLabels**](docs/IntegrationsApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*IntegrationsApi* | [**listZendeskKbLocales**](docs/IntegrationsApi.md#listzendeskkblocales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales
*IntegrationsApi* | [**listZendeskKbSections**](docs/IntegrationsApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*IntegrationsApi* | [**messagingWebhook**](docs/IntegrationsApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*IntegrationsApi* | [**messagingWebhookHead**](docs/IntegrationsApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head
*IntegrationsApi* | [**resolveIntegrationGatewayToken**](docs/IntegrationsApi.md#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token
*IntegrationsApi* | [**searchIntegrations**](docs/IntegrationsApi.md#searchintegrations) | **POST** /v2/integrations/{slug} | Search Integrations
*IntegrationsApi* | [**shopRedact**](docs/IntegrationsApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*IntegrationsApi* | [**updateAdminConsent**](docs/IntegrationsApi.md#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent
*IntegrationsApi* | [**updateAllowedDirectories**](docs/IntegrationsApi.md#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories
*LogsApi* | [**searchLogs**](docs/LogsApi.md#searchlogs) | **POST** /v2/logs/search | Search logs
*MCPConnectorsApi* | [**createMcpConnector**](docs/MCPConnectorsApi.md#createmcpconnector) | **POST** /v2/mcp_connectors/create | Create Mcp Connector
*MCPConnectorsApi* | [**deleteMcpConnector**](docs/MCPConnectorsApi.md#deletemcpconnector) | **DELETE** /v2/mcp_connectors/{connector_id} | Delete Mcp Connector
*MCPConnectorsApi* | [**getMcpConnector**](docs/MCPConnectorsApi.md#getmcpconnector) | **GET** /v2/mcp_connectors/{connector_id} | Get Mcp Connector
*MCPConnectorsApi* | [**mcpConnectorOauthAuthorizationUrl**](docs/MCPConnectorsApi.md#mcpconnectoroauthauthorizationurl) | **GET** /v2/mcp_connectors/oauth/requests/{request_id}/url | Mcp Connector Oauth Authorization Url
*MCPConnectorsApi* | [**searchMcpConnectors**](docs/MCPConnectorsApi.md#searchmcpconnectors) | **POST** /v2/mcp_connectors/search | Search Mcp Connectors
*MCPConnectorsApi* | [**startMcpConnectorOauth**](docs/MCPConnectorsApi.md#startmcpconnectoroauth) | **POST** /v2/mcp_connectors/{connector_id}/oauth/authorize | Start Mcp Connector Oauth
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
*MeApi* | [**recordAffiliateReferral**](docs/MeApi.md#recordaffiliatereferral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral
*MeApi* | [**reportClientError**](docs/MeApi.md#reportclienterror) | **POST** /v2/users/me/client-errors | Report Client Error
*MeApi* | [**saveAistudioOnboardingSetup**](docs/MeApi.md#saveaistudioonboardingsetup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup
*MeApi* | [**saveAmicitedOnboardingIntegrations**](docs/MeApi.md#saveamicitedonboardingintegrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations
*MeApi* | [**saveOnboardingProfile**](docs/MeApi.md#saveonboardingprofile) | **PATCH** /v2/users/me/onboarding/profile | Save Onboarding Profile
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
*NotificationSettingsApi* | [**getNotificationSettings**](docs/NotificationSettingsApi.md#getnotificationsettings) | **GET** /v2/settings/notifications | Get Notification Settings
*NotificationSettingsApi* | [**listNotificationDeliveries**](docs/NotificationSettingsApi.md#listnotificationdeliveries) | **GET** /v2/settings/notification/deliveries | List Notification Deliveries
*NotificationSettingsApi* | [**renderNotificationDelivery**](docs/NotificationSettingsApi.md#rendernotificationdelivery) | **GET** /v2/settings/notification/deliveries/{delivery_id}/html | Render Notification Delivery
*NotificationSettingsApi* | [**updateNotificationSettings**](docs/NotificationSettingsApi.md#updatenotificationsettings) | **PUT** /v2/settings/notifications | Update Notification Settings
*NotificationsApi* | [**cancelNotificationQueueForWorkspace**](docs/NotificationsApi.md#cancelnotificationqueueforworkspace) | **DELETE** /v2/notifications/queue/workspaces/{target_workspace_id} | Cancel Notification Queue For Workspace
*NotificationsApi* | [**createSequenceStep**](docs/NotificationsApi.md#createsequencestep) | **POST** /v2/notifications/marketing/sequence/steps | Create Sequence Step
*NotificationsApi* | [**deleteNotificationDelivery**](docs/NotificationsApi.md#deletenotificationdelivery) | **DELETE** /v2/notifications/queue/history/{delivery_id} | Delete Notification Delivery
*NotificationsApi* | [**deleteSequenceStep**](docs/NotificationsApi.md#deletesequencestep) | **DELETE** /v2/notifications/marketing/sequence/steps/{step_id} | Delete Sequence Step
*NotificationsApi* | [**getDigestTrophy**](docs/NotificationsApi.md#getdigesttrophy) | **GET** /v2/public/notifications/digest-trophy.png | Get Digest Trophy
*NotificationsApi* | [**getMarketingAccess**](docs/NotificationsApi.md#getmarketingaccess) | **GET** /v2/notifications/marketing/access | Get Marketing Access
*NotificationsApi* | [**listNotificationDeliveryHistory**](docs/NotificationsApi.md#listnotificationdeliveryhistory) | **GET** /v2/notifications/queue/history | List Notification Delivery History
*NotificationsApi* | [**listNotificationDeliveryHistoryDaily**](docs/NotificationsApi.md#listnotificationdeliveryhistorydaily) | **GET** /v2/notifications/queue/history/daily | List Notification Delivery History Daily
*NotificationsApi* | [**listNotificationQueueRecipients**](docs/NotificationsApi.md#listnotificationqueuerecipients) | **GET** /v2/notifications/queue/workspaces/{target_workspace_id}/recipients | List Notification Queue Recipients
*NotificationsApi* | [**listSequenceSteps**](docs/NotificationsApi.md#listsequencesteps) | **GET** /v2/notifications/marketing/sequence/steps | List Sequence Steps
*NotificationsApi* | [**previewNotificationEmail**](docs/NotificationsApi.md#previewnotificationemail) | **POST** /v2/notifications/queue/preview | Preview Notification Email
*NotificationsApi* | [**renderCampaignDraft**](docs/NotificationsApi.md#rendercampaigndraft) | **POST** /v2/notifications/marketing/render | Render Campaign Draft
*NotificationsApi* | [**renderNotificationDeliveryHistoryEmail**](docs/NotificationsApi.md#rendernotificationdeliveryhistoryemail) | **GET** /v2/notifications/queue/history/{delivery_id}/email | Render Notification Delivery History Email
*NotificationsApi* | [**searchUsersForMarketing**](docs/NotificationsApi.md#searchusersformarketing) | **GET** /v2/notifications/search/users | Search Users For Marketing
*NotificationsApi* | [**searchWorkspacesForMarketing**](docs/NotificationsApi.md#searchworkspacesformarketing) | **GET** /v2/notifications/search/workspaces | Search Workspaces For Marketing
*NotificationsApi* | [**sendMarketingTestEmail**](docs/NotificationsApi.md#sendmarketingtestemail) | **POST** /v2/notifications/marketing/send-test | Send Marketing Test Email
*NotificationsApi* | [**summarizeNotificationQueue**](docs/NotificationsApi.md#summarizenotificationqueue) | **GET** /v2/notifications/queue/workspaces | Summarize Notification Queue
*NotificationsApi* | [**updateSequenceStep**](docs/NotificationsApi.md#updatesequencestep) | **PUT** /v2/notifications/marketing/sequence/steps/{step_id} | Update Sequence Step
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
*ProductFruitsApi* | [**listProductFruitsKbCategories**](docs/ProductFruitsApi.md#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories
*ProductFruitsApi* | [**listProductFruitsKbLanguages**](docs/ProductFruitsApi.md#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages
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
*ProjectIssuesApi* | [**deleteIssuesByStatus**](docs/ProjectIssuesApi.md#deleteissuesbystatus) | **DELETE** /v2/projects/{project_id}/issues/by-status/{status} | Delete Issues By Status
*ProjectIssuesApi* | [**dispatchIssue**](docs/ProjectIssuesApi.md#dispatchissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/dispatch | Dispatch Issue
*ProjectIssuesApi* | [**getProjectIssue**](docs/ProjectIssuesApi.md#getprojectissue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue
*ProjectIssuesApi* | [**reopenIssuesByStatus**](docs/ProjectIssuesApi.md#reopenissuesbystatus) | **POST** /v2/projects/{project_id}/issues/by-status/{status}/reopen | Reopen Issues By Status
*ProjectIssuesApi* | [**searchProjectIssues**](docs/ProjectIssuesApi.md#searchprojectissues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues
*ProjectIssuesApi* | [**updateProjectIssue**](docs/ProjectIssuesApi.md#updateprojectissue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue
*ProjectIssuesApi* | [**uploadArtefact**](docs/ProjectIssuesApi.md#uploadartefact) | **POST** /v2/projects/{project_id}/issues/{issue_id}/artefacts | Upload Artefact
*PromptsApi* | [**createPrompt**](docs/PromptsApi.md#createprompt) | **POST** /v2/prompts/create | Create Prompt
*PromptsApi* | [**createPromptCategory**](docs/PromptsApi.md#createpromptcategory) | **POST** /v2/prompts/categories/create | Create Prompt Category
*PromptsApi* | [**deletePrompt**](docs/PromptsApi.md#deleteprompt) | **DELETE** /v2/prompts/{prompt_id} | Delete Prompt
*PromptsApi* | [**deletePromptCategory**](docs/PromptsApi.md#deletepromptcategory) | **DELETE** /v2/prompts/categories/{cat_id} | Delete Prompt Category
*PromptsApi* | [**optimizePrompt**](docs/PromptsApi.md#optimizeprompt) | **POST** /v2/prompts/optimize | Optimize Prompt
*PromptsApi* | [**searchPromptCategories**](docs/PromptsApi.md#searchpromptcategories) | **POST** /v2/prompts/categories/search | Search Prompt Categories
*PromptsApi* | [**searchPrompts**](docs/PromptsApi.md#searchprompts) | **POST** /v2/prompts/search | Search Prompts
*PromptsApi* | [**updatePrompt**](docs/PromptsApi.md#updateprompt) | **PUT** /v2/prompts/{prompt_id} | Update Prompt
*PromptsApi* | [**updatePromptCategory**](docs/PromptsApi.md#updatepromptcategory) | **PUT** /v2/prompts/categories/{cat_id} | Update Prompt Category
*RunnersApi* | [**deleteRunner**](docs/RunnersApi.md#deleterunner) | **DELETE** /v2/runners/{runner_id} | Delete Runner
*RunnersApi* | [**listRunners**](docs/RunnersApi.md#listrunners) | **GET** /v2/runners/ | List Runners
*RunnersApi* | [**registerRunner**](docs/RunnersApi.md#registerrunner) | **POST** /v2/runners/register | Register Runner
*RunnersApi* | [**runnerActivityEvent**](docs/RunnersApi.md#runneractivityevent) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/event | Runner Activity Event
*RunnersApi* | [**runnerClaim**](docs/RunnersApi.md#runnerclaim) | **POST** /v2/runners/{runner_id}/claim | Runner Claim
*RunnersApi* | [**runnerHeartbeat**](docs/RunnersApi.md#runnerheartbeat) | **POST** /v2/runners/{runner_id}/heartbeat | Runner Heartbeat
*RunnersApi* | [**runnerLog**](docs/RunnersApi.md#runnerlog) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/log | Runner Log
*RunnersApi* | [**runnerResult**](docs/RunnersApi.md#runnerresult) | **POST** /v2/runners/{runner_id}/tasks/{issue_id}/result | Runner Result
*SERPApi* | [**serpSearch**](docs/SERPApi.md#serpsearch) | **POST** /v2/serp/serp/search | Serp Search
*SERPApi* | [**serpVolumes**](docs/SERPApi.md#serpvolumes) | **POST** /v2/serp/serp/volumes | Serp Volumes
*SERPApi* | [**serpVolumesPingback**](docs/SERPApi.md#serpvolumespingback) | **GET** /v2/serp/serp/volumes/pingback/{token}/{id}/{tag} | Serp Volumes Pingback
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
*ShopifyApi* | [**contentUpdated**](docs/ShopifyApi.md#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated
*ShopifyApi* | [**customerDataRequest**](docs/ShopifyApi.md#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request
*ShopifyApi* | [**customerRedact**](docs/ShopifyApi.md#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact
*ShopifyApi* | [**getShopify**](docs/ShopifyApi.md#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify
*ShopifyApi* | [**shopRedact**](docs/ShopifyApi.md#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact
*SlackApi* | [**getSlackChannels**](docs/SlackApi.md#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels
*SlackApi* | [**getSlackWorkspaces**](docs/SlackApi.md#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces
*TagsApi* | [**createTag**](docs/TagsApi.md#createtag) | **POST** /v2/tags/create | Create Tag
*TagsApi* | [**deleteTag**](docs/TagsApi.md#deletetag) | **DELETE** /v2/tags/{tag_id} | Delete Tag
*TagsApi* | [**searchTags**](docs/TagsApi.md#searchtags) | **POST** /v2/tags/search | Search Tags
*TagsApi* | [**updateTag**](docs/TagsApi.md#updatetag) | **PUT** /v2/tags/{tag_id} | Update Tag
*V3Api* | [**cancelFlowSessionV3**](docs/V3Api.md#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3
*V3Api* | [**createChatbotSessionV3**](docs/V3Api.md#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3
*V3Api* | [**createFlowSessionV3**](docs/V3Api.md#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3
*V3Api* | [**createMessageFeedbackV3**](docs/V3Api.md#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3
*V3Api* | [**createV3FlowAssistantSession**](docs/V3Api.md#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session
*V3Api* | [**deleteAttachmentV3**](docs/V3Api.md#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3
*V3Api* | [**fireChatHookV3**](docs/V3Api.md#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3
*V3Api* | [**fireSessionClosed**](docs/V3Api.md#firesessionclosed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed
*V3Api* | [**getAllComponentsV3**](docs/V3Api.md#getallcomponentsv3) | **GET** /v3/flows/components/all | Get All Components V3
*V3Api* | [**getArtefactContentV3**](docs/V3Api.md#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content
*V3Api* | [**getAttachmentsV3**](docs/V3Api.md#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3
*V3Api* | [**getTool**](docs/V3Api.md#gettool) | **GET** /v3/tools/{step_name} | Get Tool
*V3Api* | [**getV3Components**](docs/V3Api.md#getv3components) | **GET** /v3/flows/components/v3 | Get V3 Components
*V3Api* | [**goBackV3**](docs/V3Api.md#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3
*V3Api* | [**invokeFlowResponseV3**](docs/V3Api.md#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3
*V3Api* | [**invokeSearchV3**](docs/V3Api.md#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3
*V3Api* | [**invokeV3FlowAssistantResponse**](docs/V3Api.md#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response
*V3Api* | [**listTools**](docs/V3Api.md#listtools) | **GET** /v3/tools | List Tools
*V3Api* | [**pollFlowResponseV3**](docs/V3Api.md#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3
*V3Api* | [**pollUiElementAssistant**](docs/V3Api.md#polluielementassistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant
*V3Api* | [**pollV3FlowAssistantResponse**](docs/V3Api.md#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response
*V3Api* | [**resumeHookV3**](docs/V3Api.md#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3
*V3Api* | [**startUiElementAssistant**](docs/V3Api.md#startuielementassistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant
*V3Api* | [**updateSessionVariablesV3**](docs/V3Api.md#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3
*V3Api* | [**uploadAttachmentsV3**](docs/V3Api.md#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3
*V3Api* | [**validateComponent**](docs/V3Api.md#validatecomponent) | **POST** /v3/flows/components/{component_id}/validate | Validate Component
*V3Api* | [**validateFlow**](docs/V3Api.md#validateflow) | **POST** /v3/flows/validate | Validate Flow
*WebAuthApi* | [**getUser**](docs/WebAuthApi.md#getuser) | **GET** /v2/auth/me | Get User
*WellKnownApi* | [**aistudioProtectedResourceMetadata**](docs/WellKnownApi.md#aistudioprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/aistudio | Aistudio Protected Resource Metadata
*WellKnownApi* | [**amicitedProtectedResourceMetadata**](docs/WellKnownApi.md#amicitedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited/{workspace_id} | Amicited Protected Resource Metadata
*WellKnownApi* | [**amicitedSharedProtectedResourceMetadata**](docs/WellKnownApi.md#amicitedsharedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited | Amicited Shared Protected Resource Metadata
*WellKnownApi* | [**marketingProtectedResourceMetadata**](docs/WellKnownApi.md#marketingprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/marketing | Marketing Protected Resource Metadata
*WellKnownApi* | [**oauthAuthorizationServerMetadata**](docs/WellKnownApi.md#oauthauthorizationservermetadata) | **GET** /.well-known/oauth-authorization-server | Oauth Authorization Server Metadata
*WellKnownApi* | [**openaiAppsChallenge**](docs/WellKnownApi.md#openaiappschallenge) | **GET** /.well-known/openai-apps-challenge | Openai Apps Challenge
*WellKnownApi* | [**openidConfiguration**](docs/WellKnownApi.md#openidconfiguration) | **GET** /.well-known/openid-configuration | Openid Configuration
*WixApi* | [**getMembers**](docs/WixApi.md#getmembers) | **GET** /v2/integrations/wix/members | Get Members
*WordPressApi* | [**getWordpressPostCategories**](docs/WordPressApi.md#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories
*WordPressApi* | [**getWordpressPostTags**](docs/WordPressApi.md#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags
*WordPressApi* | [**getWordpressSites**](docs/WordPressApi.md#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites
*WorkspaceModelsApi* | [**bulkDeleteWorkspaceModels**](docs/WorkspaceModelsApi.md#bulkdeleteworkspacemodels) | **POST** /v2/workspace_models/delete | Bulk Delete Workspace Models
*WorkspaceModelsApi* | [**createWorkspaceModel**](docs/WorkspaceModelsApi.md#createworkspacemodel) | **POST** /v2/workspace_models/create | Create Workspace Model
*WorkspaceModelsApi* | [**deleteWorkspaceModel**](docs/WorkspaceModelsApi.md#deleteworkspacemodel) | **DELETE** /v2/workspace_models/{workspace_model_id} | Delete Workspace Model
*WorkspaceModelsApi* | [**getAvailableModels**](docs/WorkspaceModelsApi.md#getavailablemodels) | **GET** /v2/workspace_models/available | Get Available Models
*WorkspaceModelsApi* | [**searchWorkspaceModels**](docs/WorkspaceModelsApi.md#searchworkspacemodels) | **POST** /v2/workspace_models/search | Search Workspace Models
*WorkspaceModelsApi* | [**setDefaultWorkspaceModel**](docs/WorkspaceModelsApi.md#setdefaultworkspacemodel) | **POST** /v2/workspace_models/{workspace_model_id}/set-default | Set Default Workspace Model
*WorkspaceModelsApi* | [**updateWorkspaceModel**](docs/WorkspaceModelsApi.md#updateworkspacemodel) | **PUT** /v2/workspace_models/{workspace_model_id} | Update Workspace Model
*WorkspacesApi* | [**acceptInvitation**](docs/WorkspacesApi.md#acceptinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/accept | Accept Invitation
*WorkspacesApi* | [**addWorkspaceUser**](docs/WorkspacesApi.md#addworkspaceuser) | **POST** /v2/workspaces/{workspace_id}/add-member | Add Workspace User
*WorkspacesApi* | [**cancelWorkspaceInvitation**](docs/WorkspacesApi.md#cancelworkspaceinvitation) | **DELETE** /v2/workspaces/{workspace_id}/invitations/{invitation_id} | Cancel Workspace Invitation
*WorkspacesApi* | [**createWorkspace**](docs/WorkspacesApi.md#createworkspace) | **POST** /v2/workspaces/create | Create Workspace
*WorkspacesApi* | [**declineInvitation**](docs/WorkspacesApi.md#declineinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/decline | Decline Invitation
*WorkspacesApi* | [**deleteWorkspace**](docs/WorkspacesApi.md#deleteworkspace) | **DELETE** /v2/workspaces/{workspace_id} | Delete Workspace
*WorkspacesApi* | [**deleteWorkspaceUser**](docs/WorkspacesApi.md#deleteworkspaceuser) | **DELETE** /v2/workspaces/{workspace_id}/{user_id} | Delete Workspace User
*WorkspacesApi* | [**getMyInvitations**](docs/WorkspacesApi.md#getmyinvitations) | **GET** /v2/workspaces/me/invitations | Get My Invitations
*WorkspacesApi* | [**getWorkspace**](docs/WorkspacesApi.md#getworkspace) | **POST** /v2/workspaces/{workspace_id} | Get Workspace
*WorkspacesApi* | [**getWorkspaceInvitations**](docs/WorkspacesApi.md#getworkspaceinvitations) | **GET** /v2/workspaces/{workspace_id}/invitations | Get Workspace Invitations
*WorkspacesApi* | [**searchMyWorkspaces**](docs/WorkspacesApi.md#searchmyworkspaces) | **POST** /v2/workspaces/me/my_workspaces | Search My Workspaces
*WorkspacesApi* | [**searchWorkspaceUsers**](docs/WorkspacesApi.md#searchworkspaceusers) | **POST** /v2/workspaces/{workspace_id}/users | Search Workspace Users
*WorkspacesApi* | [**transferWorkspaceOwnership**](docs/WorkspacesApi.md#transferworkspaceownership) | **POST** /v2/workspaces/{workspace_id}/transfer-ownership/{new_owner_user_id} | Transfer Workspace Ownership
*WorkspacesApi* | [**updateWorkspace**](docs/WorkspacesApi.md#updateworkspace) | **PUT** /v2/workspaces/{workspace_id} | Update Workspace
*WorkspacesApi* | [**updateWorkspaceCreditAlertThreshold**](docs/WorkspacesApi.md#updateworkspacecreditalertthreshold) | **PUT** /v2/workspaces/{workspace_id}/credit-alert-threshold | Update Workspace Credit Alert Threshold
*WorkspacesApi* | [**updateWorkspaceCreditLimit**](docs/WorkspacesApi.md#updateworkspacecreditlimit) | **PUT** /v2/workspaces/{workspace_id}/credit-limit | Update Workspace Credit Limit
*WorkspacesApi* | [**updateWorkspaceUser**](docs/WorkspacesApi.md#updateworkspaceuser) | **PUT** /v2/workspaces/{workspace_id}/{user_id} | Update Workspace User
*ZendeskApi* | [**listZendeskKbCategories**](docs/ZendeskApi.md#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories
*ZendeskApi* | [**listZendeskKbLabels**](docs/ZendeskApi.md#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels
*ZendeskApi* | [**listZendeskKbLocales**](docs/ZendeskApi.md#listzendeskkblocales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales
*ZendeskApi* | [**listZendeskKbSections**](docs/ZendeskApi.md#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections
*ZendeskChannelApi* | [**messagingWebhook**](docs/ZendeskChannelApi.md#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook
*ZendeskChannelApi* | [**messagingWebhookHead**](docs/ZendeskChannelApi.md#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head


### Documentation For Models

 - [A11yCheckResultSchema](docs/A11yCheckResultSchema.md)
 - [A11yReviewListResponse](docs/A11yReviewListResponse.md)
 - [A11yReviewReportResponse](docs/A11yReviewReportResponse.md)
 - [A11yReviewScheduleResponse](docs/A11yReviewScheduleResponse.md)
 - [AIProjectTemplateCardResponse](docs/AIProjectTemplateCardResponse.md)
 - [AIProjectTemplateDetailResponse](docs/AIProjectTemplateDetailResponse.md)
 - [AIStudioFlowTemplateResponse](docs/AIStudioFlowTemplateResponse.md)
 - [AIStudioMCPClientConnection](docs/AIStudioMCPClientConnection.md)
 - [AIStudioMCPConnectionResponse](docs/AIStudioMCPConnectionResponse.md)
 - [AIStudioMCPConnectionsResponse](docs/AIStudioMCPConnectionsResponse.md)
 - [AIStudioMCPToolSummary](docs/AIStudioMCPToolSummary.md)
 - [AIStudioOnboardingIntegration](docs/AIStudioOnboardingIntegration.md)
 - [AIStudioOnboardingSetupRequest](docs/AIStudioOnboardingSetupRequest.md)
 - [AIStudioSystemPromptGenerateRequest](docs/AIStudioSystemPromptGenerateRequest.md)
 - [AIStudioSystemPromptResponse](docs/AIStudioSystemPromptResponse.md)
 - [AbcClass](docs/AbcClass.md)
 - [AcquisitionChannel](docs/AcquisitionChannel.md)
 - [AdDeliveryMetricsResponse](docs/AdDeliveryMetricsResponse.md)
 - [AdPlatform](docs/AdPlatform.md)
 - [AddressListRequest](docs/AddressListRequest.md)
 - [AdsSemanticGroupEntry](docs/AdsSemanticGroupEntry.md)
 - [AdsSemanticMapResponse](docs/AdsSemanticMapResponse.md)
 - [AdsSemanticPoint](docs/AdsSemanticPoint.md)
 - [AdsSemanticPointType](docs/AdsSemanticPointType.md)
 - [AdsetEfficiencyItemResponse](docs/AdsetEfficiencyItemResponse.md)
 - [AdsetEfficiencyResponse](docs/AdsetEfficiencyResponse.md)
 - [AffiliateReferralRequest](docs/AffiliateReferralRequest.md)
 - [AgentGridBulkDeleteResponse](docs/AgentGridBulkDeleteResponse.md)
 - [AgentGridBulkInsertResponse](docs/AgentGridBulkInsertResponse.md)
 - [AgentGridCreateRequest](docs/AgentGridCreateRequest.md)
 - [AgentGridExportCsvRequest](docs/AgentGridExportCsvRequest.md)
 - [AgentGridExportCsvRequestFiltersValue](docs/AgentGridExportCsvRequestFiltersValue.md)
 - [AgentGridFieldRequest](docs/AgentGridFieldRequest.md)
 - [AgentGridFieldResponse](docs/AgentGridFieldResponse.md)
 - [AgentGridFieldType](docs/AgentGridFieldType.md)
 - [AgentGridImportError](docs/AgentGridImportError.md)
 - [AgentGridImportStartResponse](docs/AgentGridImportStartResponse.md)
 - [AgentGridImportStatusResponse](docs/AgentGridImportStatusResponse.md)
 - [AgentGridResponse](docs/AgentGridResponse.md)
 - [AgentGridRowInsertRequest](docs/AgentGridRowInsertRequest.md)
 - [AgentGridRowInsertResponse](docs/AgentGridRowInsertResponse.md)
 - [AgentGridRowUpdateRequest](docs/AgentGridRowUpdateRequest.md)
 - [AgentGridRowsBulkDeleteRequest](docs/AgentGridRowsBulkDeleteRequest.md)
 - [AgentGridRowsBulkInsertRequest](docs/AgentGridRowsBulkInsertRequest.md)
 - [AgentGridSearchListRequest](docs/AgentGridSearchListRequest.md)
 - [AgentGridSearchRequest](docs/AgentGridSearchRequest.md)
 - [AgentGridSearchResponse](docs/AgentGridSearchResponse.md)
 - [AgentGridUpdateRequest](docs/AgentGridUpdateRequest.md)
 - [AgentPromptCandidate](docs/AgentPromptCandidate.md)
 - [AgentTeamProjectChatRequest](docs/AgentTeamProjectChatRequest.md)
 - [AgentTeamProjectCreate](docs/AgentTeamProjectCreate.md)
 - [AgentTeamProjectResponse](docs/AgentTeamProjectResponse.md)
 - [AgentTeamProjectSearchRequest](docs/AgentTeamProjectSearchRequest.md)
 - [AgentTeamProjectUpdate](docs/AgentTeamProjectUpdate.md)
 - [AiShareOfVoiceOverviewResponse](docs/AiShareOfVoiceOverviewResponse.md)
 - [AirtableBaseResponse](docs/AirtableBaseResponse.md)
 - [AirtableBasesResponse](docs/AirtableBasesResponse.md)
 - [AirtableFieldResponse](docs/AirtableFieldResponse.md)
 - [AirtableTableResponse](docs/AirtableTableResponse.md)
 - [AirtableTablesResponse](docs/AirtableTablesResponse.md)
 - [AirtableViewResponse](docs/AirtableViewResponse.md)
 - [AllFlowsSearchRequest](docs/AllFlowsSearchRequest.md)
 - [AlternateToBadTargetSchema](docs/AlternateToBadTargetSchema.md)
 - [AmICitedAcquisitionPageRowResponse](docs/AmICitedAcquisitionPageRowResponse.md)
 - [AmICitedAcquisitionQueryRowResponse](docs/AmICitedAcquisitionQueryRowResponse.md)
 - [AmICitedAdDeliveryPoint](docs/AmICitedAdDeliveryPoint.md)
 - [AmICitedAdEfficiencyPoint](docs/AmICitedAdEfficiencyPoint.md)
 - [AmICitedAdImpactVerdict](docs/AmICitedAdImpactVerdict.md)
 - [AmICitedAdIntensityPeriod](docs/AmICitedAdIntensityPeriod.md)
 - [AmICitedAdPeriodPerformance](docs/AmICitedAdPeriodPerformance.md)
 - [AmICitedAdPlatformCost](docs/AmICitedAdPlatformCost.md)
 - [AmICitedAdsCorrelationDiagnostic](docs/AmICitedAdsCorrelationDiagnostic.md)
 - [AmICitedAdsCorrelations](docs/AmICitedAdsCorrelations.md)
 - [AmICitedAdsRadarAd](docs/AmICitedAdsRadarAd.md)
 - [AmICitedAdsRadarAdPrompt](docs/AmICitedAdsRadarAdPrompt.md)
 - [AmICitedAdsRadarAdvertiser](docs/AmICitedAdsRadarAdvertiser.md)
 - [AmICitedAdsRadarAdvertiserDay](docs/AmICitedAdsRadarAdvertiserDay.md)
 - [AmICitedAdsRadarDay](docs/AmICitedAdsRadarDay.md)
 - [AmICitedAdsRadarResponse](docs/AmICitedAdsRadarResponse.md)
 - [AmICitedAdsRadarTotals](docs/AmICitedAdsRadarTotals.md)
 - [AmICitedAgentRunQuotaResponse](docs/AmICitedAgentRunQuotaResponse.md)
 - [AmICitedAiKeywordVolumeRequest](docs/AmICitedAiKeywordVolumeRequest.md)
 - [AmICitedAiKeywordVolumeResponse](docs/AmICitedAiKeywordVolumeResponse.md)
 - [AmICitedAiKeywordVolumesResponse](docs/AmICitedAiKeywordVolumesResponse.md)
 - [AmICitedAiMonthlySearchResponse](docs/AmICitedAiMonthlySearchResponse.md)
 - [AmICitedAlertChannels](docs/AmICitedAlertChannels.md)
 - [AmICitedAlertSettings](docs/AmICitedAlertSettings.md)
 - [AmICitedAnswerFeatureElement](docs/AmICitedAnswerFeatureElement.md)
 - [AmICitedAnswerFeatureTable](docs/AmICitedAnswerFeatureTable.md)
 - [AmICitedAnswerFeatures](docs/AmICitedAnswerFeatures.md)
 - [AmICitedArticleGenerateRequest](docs/AmICitedArticleGenerateRequest.md)
 - [AmICitedArticleListResponse](docs/AmICitedArticleListResponse.md)
 - [AmICitedArticlePostType](docs/AmICitedArticlePostType.md)
 - [AmICitedArticlePromptItem](docs/AmICitedArticlePromptItem.md)
 - [AmICitedArticlePromptsResponse](docs/AmICitedArticlePromptsResponse.md)
 - [AmICitedArticlePublicShareRequest](docs/AmICitedArticlePublicShareRequest.md)
 - [AmICitedArticleResponse](docs/AmICitedArticleResponse.md)
 - [AmICitedArticleUpdateRequest](docs/AmICitedArticleUpdateRequest.md)
 - [AmICitedAttributionQa](docs/AmICitedAttributionQa.md)
 - [AmICitedAttributionQaCheck](docs/AmICitedAttributionQaCheck.md)
 - [AmICitedAttributionRowResponse](docs/AmICitedAttributionRowResponse.md)
 - [AmICitedAuthorityBandsResponse](docs/AmICitedAuthorityBandsResponse.md)
 - [AmICitedAuthorityCorrelationCellResponse](docs/AmICitedAuthorityCorrelationCellResponse.md)
 - [AmICitedAuthorityCorrelationDateRangeResponse](docs/AmICitedAuthorityCorrelationDateRangeResponse.md)
 - [AmICitedAuthorityCorrelationPairResponse](docs/AmICitedAuthorityCorrelationPairResponse.md)
 - [AmICitedAuthorityCorrelationResponse](docs/AmICitedAuthorityCorrelationResponse.md)
 - [AmICitedAuthorityCoverageResponse](docs/AmICitedAuthorityCoverageResponse.md)
 - [AmICitedAuthorityDateRangeResponse](docs/AmICitedAuthorityDateRangeResponse.md)
 - [AmICitedAuthorityHistoryPointResponse](docs/AmICitedAuthorityHistoryPointResponse.md)
 - [AmICitedAuthorityHostProviderPositionsResponse](docs/AmICitedAuthorityHostProviderPositionsResponse.md)
 - [AmICitedAuthorityHostResponse](docs/AmICitedAuthorityHostResponse.md)
 - [AmICitedAuthorityPositionResponse](docs/AmICitedAuthorityPositionResponse.md)
 - [AmICitedAuthorityPositionsResponse](docs/AmICitedAuthorityPositionsResponse.md)
 - [AmICitedAuthorityResponse](docs/AmICitedAuthorityResponse.md)
 - [AmICitedAuthorityRowResponse](docs/AmICitedAuthorityRowResponse.md)
 - [AmICitedAvailablePlatformResourceResponse](docs/AmICitedAvailablePlatformResourceResponse.md)
 - [AmICitedAvailablePlatformResourcesResponse](docs/AmICitedAvailablePlatformResourcesResponse.md)
 - [AmICitedBlendedAcquisition](docs/AmICitedBlendedAcquisition.md)
 - [AmICitedBrandOverrideCreateRequest](docs/AmICitedBrandOverrideCreateRequest.md)
 - [AmICitedBrandOverrideListResponse](docs/AmICitedBrandOverrideListResponse.md)
 - [AmICitedBrandOverrideResponse](docs/AmICitedBrandOverrideResponse.md)
 - [AmICitedBrandVisibilityRunRequest](docs/AmICitedBrandVisibilityRunRequest.md)
 - [AmICitedBrandVisibilityRunResponse](docs/AmICitedBrandVisibilityRunResponse.md)
 - [AmICitedCacRoasChannelRollup](docs/AmICitedCacRoasChannelRollup.md)
 - [AmICitedCacRoasRow](docs/AmICitedCacRoasRow.md)
 - [AmICitedCampaignDiagnosticsResponse](docs/AmICitedCampaignDiagnosticsResponse.md)
 - [AmICitedCampaignPerformance](docs/AmICitedCampaignPerformance.md)
 - [AmICitedCampaignPerformanceRowResponse](docs/AmICitedCampaignPerformanceRowResponse.md)
 - [AmICitedCampaignSpendShare](docs/AmICitedCampaignSpendShare.md)
 - [AmICitedChannelGa4Bucket](docs/AmICitedChannelGa4Bucket.md)
 - [AmICitedChannelLiftAssociation](docs/AmICitedChannelLiftAssociation.md)
 - [AmICitedChannelPerformance](docs/AmICitedChannelPerformance.md)
 - [AmICitedChannelSpendBucket](docs/AmICitedChannelSpendBucket.md)
 - [AmICitedCitationGapDateRangeResponse](docs/AmICitedCitationGapDateRangeResponse.md)
 - [AmICitedCitationsTimeseriesResponse](docs/AmICitedCitationsTimeseriesResponse.md)
 - [AmICitedCitationsTimeseriesRow](docs/AmICitedCitationsTimeseriesRow.md)
 - [AmICitedCitedHostsResponse](docs/AmICitedCitedHostsResponse.md)
 - [AmICitedCitedPageChange](docs/AmICitedCitedPageChange.md)
 - [AmICitedCitedPageChangesResponse](docs/AmICitedCitedPageChangesResponse.md)
 - [AmICitedCitedPageSignalChange](docs/AmICitedCitedPageSignalChange.md)
 - [AmICitedClarityOverviewResponse](docs/AmICitedClarityOverviewResponse.md)
 - [AmICitedClarityPageTrendResponse](docs/AmICitedClarityPageTrendResponse.md)
 - [AmICitedClarityPagesResponse](docs/AmICitedClarityPagesResponse.md)
 - [AmICitedClickWaterfallResponse](docs/AmICitedClickWaterfallResponse.md)
 - [AmICitedCmsSource](docs/AmICitedCmsSource.md)
 - [AmICitedComparisonAmICitedAdDeliveryPoint](docs/AmICitedComparisonAmICitedAdDeliveryPoint.md)
 - [AmICitedComparisonAmICitedAdEfficiencyPoint](docs/AmICitedComparisonAmICitedAdEfficiencyPoint.md)
 - [AmICitedComparisonAmICitedAdPeriodPerformance](docs/AmICitedComparisonAmICitedAdPeriodPerformance.md)
 - [AmICitedComparisonAmICitedCampaignPerformance](docs/AmICitedComparisonAmICitedCampaignPerformance.md)
 - [AmICitedComparisonAmICitedCampaignSpendShare](docs/AmICitedComparisonAmICitedCampaignSpendShare.md)
 - [AmICitedComparisonAmICitedHourlyAdsOrders](docs/AmICitedComparisonAmICitedHourlyAdsOrders.md)
 - [AmICitedComparisonAmICitedSpendBucketEffectiveness](docs/AmICitedComparisonAmICitedSpendBucketEffectiveness.md)
 - [AmICitedComparisonAmICitedSpendReconciliation](docs/AmICitedComparisonAmICitedSpendReconciliation.md)
 - [AmICitedComparisonAmICitedWeekdayEffectiveness](docs/AmICitedComparisonAmICitedWeekdayEffectiveness.md)
 - [AmICitedComparisonDictStrUnionIntFloatNoneType](docs/AmICitedComparisonDictStrUnionIntFloatNoneType.md)
 - [AmICitedComparisonDictStrUnionIntFloatNoneTypeCurrentValue](docs/AmICitedComparisonDictStrUnionIntFloatNoneTypeCurrentValue.md)
 - [AmICitedCompetitorBulkCreateRequest](docs/AmICitedCompetitorBulkCreateRequest.md)
 - [AmICitedCompetitorCandidate](docs/AmICitedCompetitorCandidate.md)
 - [AmICitedCompetitorCandidatePrompt](docs/AmICitedCompetitorCandidatePrompt.md)
 - [AmICitedCompetitorCandidatesResponse](docs/AmICitedCompetitorCandidatesResponse.md)
 - [AmICitedCompetitorCitationResponse](docs/AmICitedCompetitorCitationResponse.md)
 - [AmICitedCompetitorCreateRequest](docs/AmICitedCompetitorCreateRequest.md)
 - [AmICitedCompetitorEntry](docs/AmICitedCompetitorEntry.md)
 - [AmICitedCompetitorListResponse](docs/AmICitedCompetitorListResponse.md)
 - [AmICitedCompetitorProduct](docs/AmICitedCompetitorProduct.md)
 - [AmICitedCompetitorResponse](docs/AmICitedCompetitorResponse.md)
 - [AmICitedCompetitorSourcesResponse](docs/AmICitedCompetitorSourcesResponse.md)
 - [AmICitedCompetitorStructureResponse](docs/AmICitedCompetitorStructureResponse.md)
 - [AmICitedCompetitorUpdateRequest](docs/AmICitedCompetitorUpdateRequest.md)
 - [AmICitedCompetitorVelocityResponse](docs/AmICitedCompetitorVelocityResponse.md)
 - [AmICitedCompetitorVocabularyResponse](docs/AmICitedCompetitorVocabularyResponse.md)
 - [AmICitedConcentrationPoint](docs/AmICitedConcentrationPoint.md)
 - [AmICitedContentChangeAgeBandResponse](docs/AmICitedContentChangeAgeBandResponse.md)
 - [AmICitedContentChangeCohortResponse](docs/AmICitedContentChangeCohortResponse.md)
 - [AmICitedContentChangeDateRangeResponse](docs/AmICitedContentChangeDateRangeResponse.md)
 - [AmICitedContentChangeDirectoryResponse](docs/AmICitedContentChangeDirectoryResponse.md)
 - [AmICitedContentChangeImpactPointResponse](docs/AmICitedContentChangeImpactPointResponse.md)
 - [AmICitedContentChangeImpactResponse](docs/AmICitedContentChangeImpactResponse.md)
 - [AmICitedContentChangeKeywordDayResponse](docs/AmICitedContentChangeKeywordDayResponse.md)
 - [AmICitedContentChangeKeywordResponse](docs/AmICitedContentChangeKeywordResponse.md)
 - [AmICitedContentChangeKeywordsResponse](docs/AmICitedContentChangeKeywordsResponse.md)
 - [AmICitedContentChangeMonthlyImpactResponse](docs/AmICitedContentChangeMonthlyImpactResponse.md)
 - [AmICitedContentChangeRowResponse](docs/AmICitedContentChangeRowResponse.md)
 - [AmICitedContentChangeScorecardResponse](docs/AmICitedContentChangeScorecardResponse.md)
 - [AmICitedContentChangeTimelineDayResponse](docs/AmICitedContentChangeTimelineDayResponse.md)
 - [AmICitedContentChangeWeekResponse](docs/AmICitedContentChangeWeekResponse.md)
 - [AmICitedContentChangesResponse](docs/AmICitedContentChangesResponse.md)
 - [AmICitedContentKeywordPagePairResponse](docs/AmICitedContentKeywordPagePairResponse.md)
 - [AmICitedContentKeywordPagePairsDateRangeResponse](docs/AmICitedContentKeywordPagePairsDateRangeResponse.md)
 - [AmICitedContentKeywordPagePairsResponse](docs/AmICitedContentKeywordPagePairsResponse.md)
 - [AmICitedContributionLadder](docs/AmICitedContributionLadder.md)
 - [AmICitedContributionStep](docs/AmICitedContributionStep.md)
 - [AmICitedConversionLocationRowResponse](docs/AmICitedConversionLocationRowResponse.md)
 - [AmICitedCostComparison](docs/AmICitedCostComparison.md)
 - [AmICitedCoverageState](docs/AmICitedCoverageState.md)
 - [AmICitedCreditSpendResponse](docs/AmICitedCreditSpendResponse.md)
 - [AmICitedCtrGapBandResponse](docs/AmICitedCtrGapBandResponse.md)
 - [AmICitedCtrGapCurvePointResponse](docs/AmICitedCtrGapCurvePointResponse.md)
 - [AmICitedCtrGapCurveResponse](docs/AmICitedCtrGapCurveResponse.md)
 - [AmICitedCtrGapDateRangeResponse](docs/AmICitedCtrGapDateRangeResponse.md)
 - [AmICitedCtrGapResponse](docs/AmICitedCtrGapResponse.md)
 - [AmICitedCtrGapRowResponse](docs/AmICitedCtrGapRowResponse.md)
 - [AmICitedCtrGapSegmentResponse](docs/AmICitedCtrGapSegmentResponse.md)
 - [AmICitedDailyCostMix](docs/AmICitedDailyCostMix.md)
 - [AmICitedDashboardArea](docs/AmICitedDashboardArea.md)
 - [AmICitedDashboardEvent](docs/AmICitedDashboardEvent.md)
 - [AmICitedDashboardKpis](docs/AmICitedDashboardKpis.md)
 - [AmICitedDashboardMetricsResponse](docs/AmICitedDashboardMetricsResponse.md)
 - [AmICitedDataChatRequest](docs/AmICitedDataChatRequest.md)
 - [AmICitedDataChatSessionResponse](docs/AmICitedDataChatSessionResponse.md)
 - [AmICitedDataHealthRecheckRequest](docs/AmICitedDataHealthRecheckRequest.md)
 - [AmICitedDataHealthRecheckResponse](docs/AmICitedDataHealthRecheckResponse.md)
 - [AmICitedDecayConfidenceResponse](docs/AmICitedDecayConfidenceResponse.md)
 - [AmICitedDecayCurveResponse](docs/AmICitedDecayCurveResponse.md)
 - [AmICitedDecayPeriodResponse](docs/AmICitedDecayPeriodResponse.md)
 - [AmICitedDecayRankPointResponse](docs/AmICitedDecayRankPointResponse.md)
 - [AmICitedDecayResponse](docs/AmICitedDecayResponse.md)
 - [AmICitedDecayRowResponse](docs/AmICitedDecayRowResponse.md)
 - [AmICitedDecaySplitResponse](docs/AmICitedDecaySplitResponse.md)
 - [AmICitedDecayTotalsResponse](docs/AmICitedDecayTotalsResponse.md)
 - [AmICitedDirectoryDateRangeResponse](docs/AmICitedDirectoryDateRangeResponse.md)
 - [AmICitedDirectoryMoneyResponse](docs/AmICitedDirectoryMoneyResponse.md)
 - [AmICitedDirectoryNodeResponse](docs/AmICitedDirectoryNodeResponse.md)
 - [AmICitedDirectoryTreeResponse](docs/AmICitedDirectoryTreeResponse.md)
 - [AmICitedDomainCreateRequest](docs/AmICitedDomainCreateRequest.md)
 - [AmICitedDomainResponse](docs/AmICitedDomainResponse.md)
 - [AmICitedDomainUpdateRequest](docs/AmICitedDomainUpdateRequest.md)
 - [AmICitedDowntime](docs/AmICitedDowntime.md)
 - [AmICitedDowntimeDay](docs/AmICitedDowntimeDay.md)
 - [AmICitedDowntimePlatformSpend](docs/AmICitedDowntimePlatformSpend.md)
 - [AmICitedDowntimeWindow](docs/AmICitedDowntimeWindow.md)
 - [AmICitedEshopAnchorProduct](docs/AmICitedEshopAnchorProduct.md)
 - [AmICitedEshopAssortmentResponse](docs/AmICitedEshopAssortmentResponse.md)
 - [AmICitedEshopAttachRatePair](docs/AmICitedEshopAttachRatePair.md)
 - [AmICitedEshopBasketSizeBand](docs/AmICitedEshopBasketSizeBand.md)
 - [AmICitedEshopBundlePreview](docs/AmICitedEshopBundlePreview.md)
 - [AmICitedEshopBuyerType](docs/AmICitedEshopBuyerType.md)
 - [AmICitedEshopBuyerUnitEconomics](docs/AmICitedEshopBuyerUnitEconomics.md)
 - [AmICitedEshopCacRoasResponse](docs/AmICitedEshopCacRoasResponse.md)
 - [AmICitedEshopCalendarHoliday](docs/AmICitedEshopCalendarHoliday.md)
 - [AmICitedEshopCalendarResponse](docs/AmICitedEshopCalendarResponse.md)
 - [AmICitedEshopCalendarSlot](docs/AmICitedEshopCalendarSlot.md)
 - [AmICitedEshopCarrier](docs/AmICitedEshopCarrier.md)
 - [AmICitedEshopCarrierReturn](docs/AmICitedEshopCarrierReturn.md)
 - [AmICitedEshopCockpitResponse](docs/AmICitedEshopCockpitResponse.md)
 - [AmICitedEshopCohortCell](docs/AmICitedEshopCohortCell.md)
 - [AmICitedEshopCohortPayback](docs/AmICitedEshopCohortPayback.md)
 - [AmICitedEshopConsistencyCheck](docs/AmICitedEshopConsistencyCheck.md)
 - [AmICitedEshopCostCoveragePreview](docs/AmICitedEshopCostCoveragePreview.md)
 - [AmICitedEshopCostInputsResponse](docs/AmICitedEshopCostInputsResponse.md)
 - [AmICitedEshopCostInputsUpsertRequest](docs/AmICitedEshopCostInputsUpsertRequest.md)
 - [AmICitedEshopCostMixResponse](docs/AmICitedEshopCostMixResponse.md)
 - [AmICitedEshopCostPeriod](docs/AmICitedEshopCostPeriod.md)
 - [AmICitedEshopCoverageDay](docs/AmICitedEshopCoverageDay.md)
 - [AmICitedEshopCrossSourceResponse](docs/AmICitedEshopCrossSourceResponse.md)
 - [AmICitedEshopCurrency](docs/AmICitedEshopCurrency.md)
 - [AmICitedEshopCurrencyRatePointResponse](docs/AmICitedEshopCurrencyRatePointResponse.md)
 - [AmICitedEshopCurrencyResponse](docs/AmICitedEshopCurrencyResponse.md)
 - [AmICitedEshopCustomCostResponse](docs/AmICitedEshopCustomCostResponse.md)
 - [AmICitedEshopCustomCostUpsertRequest](docs/AmICitedEshopCustomCostUpsertRequest.md)
 - [AmICitedEshopCustomerCadence](docs/AmICitedEshopCustomerCadence.md)
 - [AmICitedEshopCustomerDay](docs/AmICitedEshopCustomerDay.md)
 - [AmICitedEshopCustomerDetailResponse](docs/AmICitedEshopCustomerDetailResponse.md)
 - [AmICitedEshopCustomerHabit](docs/AmICitedEshopCustomerHabit.md)
 - [AmICitedEshopCustomerIdentity](docs/AmICitedEshopCustomerIdentity.md)
 - [AmICitedEshopCustomerIdentityRequest](docs/AmICitedEshopCustomerIdentityRequest.md)
 - [AmICitedEshopCustomerOrder](docs/AmICitedEshopCustomerOrder.md)
 - [AmICitedEshopCustomerPreview](docs/AmICitedEshopCustomerPreview.md)
 - [AmICitedEshopCustomerProduct](docs/AmICitedEshopCustomerProduct.md)
 - [AmICitedEshopCustomerRanking](docs/AmICitedEshopCustomerRanking.md)
 - [AmICitedEshopDataAssertion](docs/AmICitedEshopDataAssertion.md)
 - [AmICitedEshopEntryFunnel](docs/AmICitedEshopEntryFunnel.md)
 - [AmICitedEshopEntryProductCohort](docs/AmICitedEshopEntryProductCohort.md)
 - [AmICitedEshopEntryProductPreview](docs/AmICitedEshopEntryProductPreview.md)
 - [AmICitedEshopEntryProductResponse](docs/AmICitedEshopEntryProductResponse.md)
 - [AmICitedEshopExpenseSource](docs/AmICitedEshopExpenseSource.md)
 - [AmICitedEshopExpenseSourceMonth](docs/AmICitedEshopExpenseSourceMonth.md)
 - [AmICitedEshopFactCoverage](docs/AmICitedEshopFactCoverage.md)
 - [AmICitedEshopGeoProfitLine](docs/AmICitedEshopGeoProfitLine.md)
 - [AmICitedEshopGeoProfitabilityResponse](docs/AmICitedEshopGeoProfitabilityResponse.md)
 - [AmICitedEshopGeographyConfidence](docs/AmICitedEshopGeographyConfidence.md)
 - [AmICitedEshopGeographyResponse](docs/AmICitedEshopGeographyResponse.md)
 - [AmICitedEshopHeatmapCell](docs/AmICitedEshopHeatmapCell.md)
 - [AmICitedEshopHourPreview](docs/AmICitedEshopHourPreview.md)
 - [AmICitedEshopKpiDeckResponse](docs/AmICitedEshopKpiDeckResponse.md)
 - [AmICitedEshopKpiValuesResponse](docs/AmICitedEshopKpiValuesResponse.md)
 - [AmICitedEshopLedgerResponse](docs/AmICitedEshopLedgerResponse.md)
 - [AmICitedEshopLedgerRow](docs/AmICitedEshopLedgerRow.md)
 - [AmICitedEshopLifecycleProxy](docs/AmICitedEshopLifecycleProxy.md)
 - [AmICitedEshopLifecycleSummary](docs/AmICitedEshopLifecycleSummary.md)
 - [AmICitedEshopLtvBand](docs/AmICitedEshopLtvBand.md)
 - [AmICitedEshopLtvByOrders](docs/AmICitedEshopLtvByOrders.md)
 - [AmICitedEshopLtvCohort](docs/AmICitedEshopLtvCohort.md)
 - [AmICitedEshopLtvCurvePoint](docs/AmICitedEshopLtvCurvePoint.md)
 - [AmICitedEshopLtvCut](docs/AmICitedEshopLtvCut.md)
 - [AmICitedEshopLtvLifespan](docs/AmICitedEshopLtvLifespan.md)
 - [AmICitedEshopLtvProjection](docs/AmICitedEshopLtvProjection.md)
 - [AmICitedEshopLtvResponse](docs/AmICitedEshopLtvResponse.md)
 - [AmICitedEshopMarginAlert](docs/AmICitedEshopMarginAlert.md)
 - [AmICitedEshopMarket](docs/AmICitedEshopMarket.md)
 - [AmICitedEshopMarketPreview](docs/AmICitedEshopMarketPreview.md)
 - [AmICitedEshopMarketingAdsResponse](docs/AmICitedEshopMarketingAdsResponse.md)
 - [AmICitedEshopMaturationResponse](docs/AmICitedEshopMaturationResponse.md)
 - [AmICitedEshopMaturationSummary](docs/AmICitedEshopMaturationSummary.md)
 - [AmICitedEshopMaturedDay](docs/AmICitedEshopMaturedDay.md)
 - [AmICitedEshopMetricGroupResponse](docs/AmICitedEshopMetricGroupResponse.md)
 - [AmICitedEshopMetricLibraryResponse](docs/AmICitedEshopMetricLibraryResponse.md)
 - [AmICitedEshopMetricResponse](docs/AmICitedEshopMetricResponse.md)
 - [AmICitedEshopMissingCostProduct](docs/AmICitedEshopMissingCostProduct.md)
 - [AmICitedEshopNamedCount](docs/AmICitedEshopNamedCount.md)
 - [AmICitedEshopNextAction](docs/AmICitedEshopNextAction.md)
 - [AmICitedEshopNextOrderGap](docs/AmICitedEshopNextOrderGap.md)
 - [AmICitedEshopNextProduct](docs/AmICitedEshopNextProduct.md)
 - [AmICitedEshopOperationsResponse](docs/AmICitedEshopOperationsResponse.md)
 - [AmICitedEshopOrderMixResponse](docs/AmICitedEshopOrderMixResponse.md)
 - [AmICitedEshopOrderSequence](docs/AmICitedEshopOrderSequence.md)
 - [AmICitedEshopOrderStatus](docs/AmICitedEshopOrderStatus.md)
 - [AmICitedEshopOrderTransitionTime](docs/AmICitedEshopOrderTransitionTime.md)
 - [AmICitedEshopOverviewResponse](docs/AmICitedEshopOverviewResponse.md)
 - [AmICitedEshopPageEconomics](docs/AmICitedEshopPageEconomics.md)
 - [AmICitedEshopPageEconomicsResponse](docs/AmICitedEshopPageEconomicsResponse.md)
 - [AmICitedEshopPaidEligibility](docs/AmICitedEshopPaidEligibility.md)
 - [AmICitedEshopPaidOrganicPreview](docs/AmICitedEshopPaidOrganicPreview.md)
 - [AmICitedEshopPaybackPoint](docs/AmICitedEshopPaybackPoint.md)
 - [AmICitedEshopPaymentMapEntry](docs/AmICitedEshopPaymentMapEntry.md)
 - [AmICitedEshopPaymentMapResponse](docs/AmICitedEshopPaymentMapResponse.md)
 - [AmICitedEshopPaymentMapUpsertRequest](docs/AmICitedEshopPaymentMapUpsertRequest.md)
 - [AmICitedEshopPaymentMethod](docs/AmICitedEshopPaymentMethod.md)
 - [AmICitedEshopPreviewsResponse](docs/AmICitedEshopPreviewsResponse.md)
 - [AmICitedEshopPriceBand](docs/AmICitedEshopPriceBand.md)
 - [AmICitedEshopPriceDispersion](docs/AmICitedEshopPriceDispersion.md)
 - [AmICitedEshopPriceDispersionCard](docs/AmICitedEshopPriceDispersionCard.md)
 - [AmICitedEshopPriceElasticity](docs/AmICitedEshopPriceElasticity.md)
 - [AmICitedEshopPriceStep](docs/AmICitedEshopPriceStep.md)
 - [AmICitedEshopPriceStudy](docs/AmICitedEshopPriceStudy.md)
 - [AmICitedEshopProduct](docs/AmICitedEshopProduct.md)
 - [AmICitedEshopProductAffinityResponse](docs/AmICitedEshopProductAffinityResponse.md)
 - [AmICitedEshopProductBundleResponse](docs/AmICitedEshopProductBundleResponse.md)
 - [AmICitedEshopProductBuyerLifetime](docs/AmICitedEshopProductBuyerLifetime.md)
 - [AmICitedEshopProductContribution](docs/AmICitedEshopProductContribution.md)
 - [AmICitedEshopProductCostBatchRequest](docs/AmICitedEshopProductCostBatchRequest.md)
 - [AmICitedEshopProductCostBatchResponse](docs/AmICitedEshopProductCostBatchResponse.md)
 - [AmICitedEshopProductCostImportResponse](docs/AmICitedEshopProductCostImportResponse.md)
 - [AmICitedEshopProductCostInForceResponse](docs/AmICitedEshopProductCostInForceResponse.md)
 - [AmICitedEshopProductCostResponse](docs/AmICitedEshopProductCostResponse.md)
 - [AmICitedEshopProductCostSetRequest](docs/AmICitedEshopProductCostSetRequest.md)
 - [AmICitedEshopProductCostUpsertRequest](docs/AmICitedEshopProductCostUpsertRequest.md)
 - [AmICitedEshopProductCostsPageResponse](docs/AmICitedEshopProductCostsPageResponse.md)
 - [AmICitedEshopProductDay](docs/AmICitedEshopProductDay.md)
 - [AmICitedEshopProductDetailResponse](docs/AmICitedEshopProductDetailResponse.md)
 - [AmICitedEshopProductFactCoverage](docs/AmICitedEshopProductFactCoverage.md)
 - [AmICitedEshopProductIdentity](docs/AmICitedEshopProductIdentity.md)
 - [AmICitedEshopProductItemset](docs/AmICitedEshopProductItemset.md)
 - [AmICitedEshopProductPartner](docs/AmICitedEshopProductPartner.md)
 - [AmICitedEshopProductPricePointResponse](docs/AmICitedEshopProductPricePointResponse.md)
 - [AmICitedEshopProductPriceSeriesResponse](docs/AmICitedEshopProductPriceSeriesResponse.md)
 - [AmICitedEshopProductRepeat](docs/AmICitedEshopProductRepeat.md)
 - [AmICitedEshopProductTrendItem](docs/AmICitedEshopProductTrendItem.md)
 - [AmICitedEshopProductTrendSummary](docs/AmICitedEshopProductTrendSummary.md)
 - [AmICitedEshopProductsResponse](docs/AmICitedEshopProductsResponse.md)
 - [AmICitedEshopProfitDriver](docs/AmICitedEshopProfitDriver.md)
 - [AmICitedEshopProfitPlanComparison](docs/AmICitedEshopProfitPlanComparison.md)
 - [AmICitedEshopProfitPlanResponse](docs/AmICitedEshopProfitPlanResponse.md)
 - [AmICitedEshopProfitPlanUpsertRequest](docs/AmICitedEshopProfitPlanUpsertRequest.md)
 - [AmICitedEshopProfitWindow](docs/AmICitedEshopProfitWindow.md)
 - [AmICitedEshopPromotion](docs/AmICitedEshopPromotion.md)
 - [AmICitedEshopPromotionsReport](docs/AmICitedEshopPromotionsReport.md)
 - [AmICitedEshopPurchaseFrequencyBucket](docs/AmICitedEshopPurchaseFrequencyBucket.md)
 - [AmICitedEshopReconciliationChannelResponse](docs/AmICitedEshopReconciliationChannelResponse.md)
 - [AmICitedEshopReconciliationCurrencyResponse](docs/AmICitedEshopReconciliationCurrencyResponse.md)
 - [AmICitedEshopReconciliationResponse](docs/AmICitedEshopReconciliationResponse.md)
 - [AmICitedEshopRefillBucket](docs/AmICitedEshopRefillBucket.md)
 - [AmICitedEshopRefillCohortTiming](docs/AmICitedEshopRefillCohortTiming.md)
 - [AmICitedEshopRefillWindow](docs/AmICitedEshopRefillWindow.md)
 - [AmICitedEshopRefundProxyMonth](docs/AmICitedEshopRefundProxyMonth.md)
 - [AmICitedEshopRepeatResponse](docs/AmICitedEshopRepeatResponse.md)
 - [AmICitedEshopReplenishmentCandidate](docs/AmICitedEshopReplenishmentCandidate.md)
 - [AmICitedEshopReplenishmentGapPreview](docs/AmICitedEshopReplenishmentGapPreview.md)
 - [AmICitedEshopReplenishmentResponse](docs/AmICitedEshopReplenishmentResponse.md)
 - [AmICitedEshopRetentionResponse](docs/AmICitedEshopRetentionResponse.md)
 - [AmICitedEshopSameItemRepeat](docs/AmICitedEshopSameItemRepeat.md)
 - [AmICitedEshopSegmentBaseline](docs/AmICitedEshopSegmentBaseline.md)
 - [AmICitedEshopSegmentCustomer](docs/AmICitedEshopSegmentCustomer.md)
 - [AmICitedEshopSegmentCustomersResponse](docs/AmICitedEshopSegmentCustomersResponse.md)
 - [AmICitedEshopSegmentDefinitionCustomersResponse](docs/AmICitedEshopSegmentDefinitionCustomersResponse.md)
 - [AmICitedEshopSegmentDefinitionListResponse](docs/AmICitedEshopSegmentDefinitionListResponse.md)
 - [AmICitedEshopSegmentDefinitionMatch](docs/AmICitedEshopSegmentDefinitionMatch.md)
 - [AmICitedEshopSegmentDefinitionResponse](docs/AmICitedEshopSegmentDefinitionResponse.md)
 - [AmICitedEshopSegmentDefinitionUpsertRequest](docs/AmICitedEshopSegmentDefinitionUpsertRequest.md)
 - [AmICitedEshopSegmentGroupRequest](docs/AmICitedEshopSegmentGroupRequest.md)
 - [AmICitedEshopSegmentGroupRequestPredicatesInner](docs/AmICitedEshopSegmentGroupRequestPredicatesInner.md)
 - [AmICitedEshopSegmentMatrixCell](docs/AmICitedEshopSegmentMatrixCell.md)
 - [AmICitedEshopSegmentMatrixResponse](docs/AmICitedEshopSegmentMatrixResponse.md)
 - [AmICitedEshopSegmentPlan](docs/AmICitedEshopSegmentPlan.md)
 - [AmICitedEshopSegmentPredicateRequest](docs/AmICitedEshopSegmentPredicateRequest.md)
 - [AmICitedEshopSegmentRecencyBand](docs/AmICitedEshopSegmentRecencyBand.md)
 - [AmICitedEshopSegmentTotals](docs/AmICitedEshopSegmentTotals.md)
 - [AmICitedEshopSegmentTransition](docs/AmICitedEshopSegmentTransition.md)
 - [AmICitedEshopSegmentTransitionsResponse](docs/AmICitedEshopSegmentTransitionsResponse.md)
 - [AmICitedEshopSegmentsResponse](docs/AmICitedEshopSegmentsResponse.md)
 - [AmICitedEshopSettingsResponse](docs/AmICitedEshopSettingsResponse.md)
 - [AmICitedEshopSettingsUpdateRequest](docs/AmICitedEshopSettingsUpdateRequest.md)
 - [AmICitedEshopStatusMapEntry](docs/AmICitedEshopStatusMapEntry.md)
 - [AmICitedEshopStatusMapResponse](docs/AmICitedEshopStatusMapResponse.md)
 - [AmICitedEshopStatusMapUpsertRequest](docs/AmICitedEshopStatusMapUpsertRequest.md)
 - [AmICitedEshopStatusRefundProxy](docs/AmICitedEshopStatusRefundProxy.md)
 - [AmICitedEshopTimeToSecondOrder](docs/AmICitedEshopTimeToSecondOrder.md)
 - [AmICitedEshopTopCustomer](docs/AmICitedEshopTopCustomer.md)
 - [AmICitedEshopTradingDaySlot](docs/AmICitedEshopTradingDaySlot.md)
 - [AmICitedEshopValueByOrderSequence](docs/AmICitedEshopValueByOrderSequence.md)
 - [AmICitedEshopWeatherCorrelation](docs/AmICitedEshopWeatherCorrelation.md)
 - [AmICitedEshopWeatherDay](docs/AmICitedEshopWeatherDay.md)
 - [AmICitedEshopWeatherPlace](docs/AmICitedEshopWeatherPlace.md)
 - [AmICitedEshopWeatherResponse](docs/AmICitedEshopWeatherResponse.md)
 - [AmICitedEshopWeatherUplift](docs/AmICitedEshopWeatherUplift.md)
 - [AmICitedFanOutGenerateRequest](docs/AmICitedFanOutGenerateRequest.md)
 - [AmICitedFanOutGenerateResponse](docs/AmICitedFanOutGenerateResponse.md)
 - [AmICitedFanOutHistoryGroup](docs/AmICitedFanOutHistoryGroup.md)
 - [AmICitedFanOutHistoryQueryItem](docs/AmICitedFanOutHistoryQueryItem.md)
 - [AmICitedFanOutHistoryResponse](docs/AmICitedFanOutHistoryResponse.md)
 - [AmICitedFanOutQueryItem](docs/AmICitedFanOutQueryItem.md)
 - [AmICitedFanOutResponse](docs/AmICitedFanOutResponse.md)
 - [AmICitedFingerprintCreateRequest](docs/AmICitedFingerprintCreateRequest.md)
 - [AmICitedFingerprintHealthSummaryResponse](docs/AmICitedFingerprintHealthSummaryResponse.md)
 - [AmICitedFingerprintListResponse](docs/AmICitedFingerprintListResponse.md)
 - [AmICitedFingerprintResponse](docs/AmICitedFingerprintResponse.md)
 - [AmICitedFreshnessBand](docs/AmICitedFreshnessBand.md)
 - [AmICitedFreshnessImpact](docs/AmICitedFreshnessImpact.md)
 - [AmICitedFreshnessPoint](docs/AmICitedFreshnessPoint.md)
 - [AmICitedGA4AcquisitionQueriesResponse](docs/AmICitedGA4AcquisitionQueriesResponse.md)
 - [AmICitedGA4AcquisitionRevenueResponse](docs/AmICitedGA4AcquisitionRevenueResponse.md)
 - [AmICitedGA4CampaignPerformanceTimeSeriesPointResponse](docs/AmICitedGA4CampaignPerformanceTimeSeriesPointResponse.md)
 - [AmICitedGA4CampaignPerformanceTimeSeriesResponse](docs/AmICitedGA4CampaignPerformanceTimeSeriesResponse.md)
 - [AmICitedGA4CleansingDiagnosticReasonResponse](docs/AmICitedGA4CleansingDiagnosticReasonResponse.md)
 - [AmICitedGA4CleansingDiagnosticsResponse](docs/AmICitedGA4CleansingDiagnosticsResponse.md)
 - [AmICitedGA4CleansingGroupRequestInput](docs/AmICitedGA4CleansingGroupRequestInput.md)
 - [AmICitedGA4CleansingGroupRequestInputPredicatesInner](docs/AmICitedGA4CleansingGroupRequestInputPredicatesInner.md)
 - [AmICitedGA4CleansingGroupRequestOutput](docs/AmICitedGA4CleansingGroupRequestOutput.md)
 - [AmICitedGA4CleansingGroupRequestOutputPredicatesInner](docs/AmICitedGA4CleansingGroupRequestOutputPredicatesInner.md)
 - [AmICitedGA4CleansingPredicateRequest](docs/AmICitedGA4CleansingPredicateRequest.md)
 - [AmICitedGA4CleansingRuleRequestInput](docs/AmICitedGA4CleansingRuleRequestInput.md)
 - [AmICitedGA4CleansingRuleRequestOutput](docs/AmICitedGA4CleansingRuleRequestOutput.md)
 - [AmICitedGA4CleansingRulesReplaceRequest](docs/AmICitedGA4CleansingRulesReplaceRequest.md)
 - [AmICitedGA4CleansingRulesResponse](docs/AmICitedGA4CleansingRulesResponse.md)
 - [AmICitedGA4ConversionValueRuleRequest](docs/AmICitedGA4ConversionValueRuleRequest.md)
 - [AmICitedGA4ConversionsLocationTimeSeriesPointResponse](docs/AmICitedGA4ConversionsLocationTimeSeriesPointResponse.md)
 - [AmICitedGA4ConversionsLocationTimeSeriesResponse](docs/AmICitedGA4ConversionsLocationTimeSeriesResponse.md)
 - [AmICitedGA4LandingPageTimeSeriesPointResponse](docs/AmICitedGA4LandingPageTimeSeriesPointResponse.md)
 - [AmICitedGA4LandingPageTimeSeriesResponse](docs/AmICitedGA4LandingPageTimeSeriesResponse.md)
 - [AmICitedGA4PersonalDataField](docs/AmICitedGA4PersonalDataField.md)
 - [AmICitedGA4ReportMetadataResponse](docs/AmICitedGA4ReportMetadataResponse.md)
 - [AmICitedGA4ReportResponse](docs/AmICitedGA4ReportResponse.md)
 - [AmICitedGA4ReportResponseItemsInner](docs/AmICitedGA4ReportResponseItemsInner.md)
 - [AmICitedGA4SettingsResponse](docs/AmICitedGA4SettingsResponse.md)
 - [AmICitedGA4SettingsUpdateRequest](docs/AmICitedGA4SettingsUpdateRequest.md)
 - [AmICitedGa4MatchRule](docs/AmICitedGa4MatchRule.md)
 - [AmICitedGapBucket](docs/AmICitedGapBucket.md)
 - [AmICitedGeneratedImage](docs/AmICitedGeneratedImage.md)
 - [AmICitedHealthScoreDayResponse](docs/AmICitedHealthScoreDayResponse.md)
 - [AmICitedHourlyAdsOrders](docs/AmICitedHourlyAdsOrders.md)
 - [AmICitedHourlyAlignment](docs/AmICitedHourlyAlignment.md)
 - [AmICitedIdentitySpaceGenerationResponse](docs/AmICitedIdentitySpaceGenerationResponse.md)
 - [AmICitedIdentitySpaceListResponse](docs/AmICitedIdentitySpaceListResponse.md)
 - [AmICitedIdentitySpaceResponse](docs/AmICitedIdentitySpaceResponse.md)
 - [AmICitedIdentitySpaceUpsertRequest](docs/AmICitedIdentitySpaceUpsertRequest.md)
 - [AmICitedImageGenerateRequest](docs/AmICitedImageGenerateRequest.md)
 - [AmICitedImageGenerateResponse](docs/AmICitedImageGenerateResponse.md)
 - [AmICitedImportConfirmRequest](docs/AmICitedImportConfirmRequest.md)
 - [AmICitedImportOptionResponse](docs/AmICitedImportOptionResponse.md)
 - [AmICitedImportOptionsRequest](docs/AmICitedImportOptionsRequest.md)
 - [AmICitedImportOptionsResponse](docs/AmICitedImportOptionsResponse.md)
 - [AmICitedImportQuoteRequest](docs/AmICitedImportQuoteRequest.md)
 - [AmICitedImportQuoteResponse](docs/AmICitedImportQuoteResponse.md)
 - [AmICitedImportantEventProfileResponse](docs/AmICitedImportantEventProfileResponse.md)
 - [AmICitedImportantEventProfileUpdateRequest](docs/AmICitedImportantEventProfileUpdateRequest.md)
 - [AmICitedInboxEntryResponse](docs/AmICitedInboxEntryResponse.md)
 - [AmICitedInboxListResponse](docs/AmICitedInboxListResponse.md)
 - [AmICitedInboxUnreadCountResponse](docs/AmICitedInboxUnreadCountResponse.md)
 - [AmICitedIncrementalityComparison](docs/AmICitedIncrementalityComparison.md)
 - [AmICitedIndexBloatAgeBandResponse](docs/AmICitedIndexBloatAgeBandResponse.md)
 - [AmICitedIndexBloatCoverageResponse](docs/AmICitedIndexBloatCoverageResponse.md)
 - [AmICitedIndexBloatDateRangeResponse](docs/AmICitedIndexBloatDateRangeResponse.md)
 - [AmICitedIndexBloatDirectoryResponse](docs/AmICitedIndexBloatDirectoryResponse.md)
 - [AmICitedIndexBloatFunnelResponse](docs/AmICitedIndexBloatFunnelResponse.md)
 - [AmICitedIndexBloatResponse](docs/AmICitedIndexBloatResponse.md)
 - [AmICitedIndexBloatRowResponse](docs/AmICitedIndexBloatRowResponse.md)
 - [AmICitedIndexBloatSitemapResponse](docs/AmICitedIndexBloatSitemapResponse.md)
 - [AmICitedIndexBloatThresholdsResponse](docs/AmICitedIndexBloatThresholdsResponse.md)
 - [AmICitedIndexBloatTimelinePointResponse](docs/AmICitedIndexBloatTimelinePointResponse.md)
 - [AmICitedIndexBloatTimelineResponse](docs/AmICitedIndexBloatTimelineResponse.md)
 - [AmICitedIndexBloatVerdictResponse](docs/AmICitedIndexBloatVerdictResponse.md)
 - [AmICitedInstagramReportResponse](docs/AmICitedInstagramReportResponse.md)
 - [AmICitedIntentBandSeries](docs/AmICitedIntentBandSeries.md)
 - [AmICitedIntentSeriesPoint](docs/AmICitedIntentSeriesPoint.md)
 - [AmICitedIntentSeriesResponse](docs/AmICitedIntentSeriesResponse.md)
 - [AmICitedInverseGapPromptResponse](docs/AmICitedInverseGapPromptResponse.md)
 - [AmICitedInverseGapPromptsResponse](docs/AmICitedInverseGapPromptsResponse.md)
 - [AmICitedInverseGapResponse](docs/AmICitedInverseGapResponse.md)
 - [AmICitedInverseGapRowResponse](docs/AmICitedInverseGapRowResponse.md)
 - [AmICitedInverseGapThresholdsResponse](docs/AmICitedInverseGapThresholdsResponse.md)
 - [AmICitedInvisibleWinnerCoverageResponse](docs/AmICitedInvisibleWinnerCoverageResponse.md)
 - [AmICitedInvisibleWinnerRowResponse](docs/AmICitedInvisibleWinnerRowResponse.md)
 - [AmICitedInvisibleWinnerThresholdsResponse](docs/AmICitedInvisibleWinnerThresholdsResponse.md)
 - [AmICitedInvisibleWinnersResponse](docs/AmICitedInvisibleWinnersResponse.md)
 - [AmICitedIssueResponse](docs/AmICitedIssueResponse.md)
 - [AmICitedIssueScanAiAnswersResponse](docs/AmICitedIssueScanAiAnswersResponse.md)
 - [AmICitedIssueScanAnswerCellResponse](docs/AmICitedIssueScanAnswerCellResponse.md)
 - [AmICitedIssueScanRequest](docs/AmICitedIssueScanRequest.md)
 - [AmICitedIssueScanResponse](docs/AmICitedIssueScanResponse.md)
 - [AmICitedIssueScanStageResponse](docs/AmICitedIssueScanStageResponse.md)
 - [AmICitedIssueStatusRequest](docs/AmICitedIssueStatusRequest.md)
 - [AmICitedIssueWeeklyAgentRequest](docs/AmICitedIssueWeeklyAgentRequest.md)
 - [AmICitedIssuesResponse](docs/AmICitedIssuesResponse.md)
 - [AmICitedItemCountBucket](docs/AmICitedItemCountBucket.md)
 - [AmICitedKeywordPagePairResponse](docs/AmICitedKeywordPagePairResponse.md)
 - [AmICitedKeywordPagePairsDateRangeResponse](docs/AmICitedKeywordPagePairsDateRangeResponse.md)
 - [AmICitedKeywordPagePairsResponse](docs/AmICitedKeywordPagePairsResponse.md)
 - [AmICitedKpiMetric](docs/AmICitedKpiMetric.md)
 - [AmICitedLagAssociation](docs/AmICitedLagAssociation.md)
 - [AmICitedLandingPageRowResponse](docs/AmICitedLandingPageRowResponse.md)
 - [AmICitedLlmsTxtRunRequest](docs/AmICitedLlmsTxtRunRequest.md)
 - [AmICitedLlmsTxtRunResponse](docs/AmICitedLlmsTxtRunResponse.md)
 - [AmICitedLocalResultOutcomeItem](docs/AmICitedLocalResultOutcomeItem.md)
 - [AmICitedLocalResultsSubmitRequest](docs/AmICitedLocalResultsSubmitRequest.md)
 - [AmICitedLocalResultsSubmitResponse](docs/AmICitedLocalResultsSubmitResponse.md)
 - [AmICitedMCPClientConnection](docs/AmICitedMCPClientConnection.md)
 - [AmICitedMCPConnectionResponse](docs/AmICitedMCPConnectionResponse.md)
 - [AmICitedMCPConnectionsResponse](docs/AmICitedMCPConnectionsResponse.md)
 - [AmICitedMCPToolSummary](docs/AmICitedMCPToolSummary.md)
 - [AmICitedMarginCorridorPoint](docs/AmICitedMarginCorridorPoint.md)
 - [AmICitedMarketingChannelCost](docs/AmICitedMarketingChannelCost.md)
 - [AmICitedMarketingChannelDayImportResponse](docs/AmICitedMarketingChannelDayImportResponse.md)
 - [AmICitedMarketingChannelDayResponse](docs/AmICitedMarketingChannelDayResponse.md)
 - [AmICitedMarketingChannelResponse](docs/AmICitedMarketingChannelResponse.md)
 - [AmICitedMarketingChannelUpsertRequest](docs/AmICitedMarketingChannelUpsertRequest.md)
 - [AmICitedMarketingSpendSourceDay](docs/AmICitedMarketingSpendSourceDay.md)
 - [AmICitedMatchedPromptResponse](docs/AmICitedMatchedPromptResponse.md)
 - [AmICitedMetaCampaignAssignment](docs/AmICitedMetaCampaignAssignment.md)
 - [AmICitedMetaCampaignAssignmentsResponse](docs/AmICitedMetaCampaignAssignmentsResponse.md)
 - [AmICitedMetaCampaignOtherDomain](docs/AmICitedMetaCampaignOtherDomain.md)
 - [AmICitedMetaCampaignScope](docs/AmICitedMetaCampaignScope.md)
 - [AmICitedMetaCampaignScopeRequest](docs/AmICitedMetaCampaignScopeRequest.md)
 - [AmICitedMetaScalingResponse](docs/AmICitedMetaScalingResponse.md)
 - [AmICitedMetricsRange](docs/AmICitedMetricsRange.md)
 - [AmICitedMetricsTimeseries](docs/AmICitedMetricsTimeseries.md)
 - [AmICitedMetricsTimeseriesRow](docs/AmICitedMetricsTimeseriesRow.md)
 - [AmICitedMonitoringAllowanceItem](docs/AmICitedMonitoringAllowanceItem.md)
 - [AmICitedMonitoringAllowanceResponse](docs/AmICitedMonitoringAllowanceResponse.md)
 - [AmICitedMonitoringDeltaResponse](docs/AmICitedMonitoringDeltaResponse.md)
 - [AmICitedMonitoringForecastResponse](docs/AmICitedMonitoringForecastResponse.md)
 - [AmICitedMonitoringItemResponse](docs/AmICitedMonitoringItemResponse.md)
 - [AmICitedMonitoringOverrides](docs/AmICitedMonitoringOverrides.md)
 - [AmICitedMonitoringPreviewRequest](docs/AmICitedMonitoringPreviewRequest.md)
 - [AmICitedMonitoringPreviewResponse](docs/AmICitedMonitoringPreviewResponse.md)
 - [AmICitedMonitoringProjectedAllowanceItem](docs/AmICitedMonitoringProjectedAllowanceItem.md)
 - [AmICitedMonitoringProjectedAllowanceResponse](docs/AmICitedMonitoringProjectedAllowanceResponse.md)
 - [AmICitedMonitoringProposal](docs/AmICitedMonitoringProposal.md)
 - [AmICitedMonitoringProposalPrompt](docs/AmICitedMonitoringProposalPrompt.md)
 - [AmICitedMonitoringSummaryResponse](docs/AmICitedMonitoringSummaryResponse.md)
 - [AmICitedMonthlyRevenueSplit](docs/AmICitedMonthlyRevenueSplit.md)
 - [AmICitedNGramGraphResponse](docs/AmICitedNGramGraphResponse.md)
 - [AmICitedNGramRowResponse](docs/AmICitedNGramRowResponse.md)
 - [AmICitedNGramWordLinkResponse](docs/AmICitedNGramWordLinkResponse.md)
 - [AmICitedNGramWordNodeResponse](docs/AmICitedNGramWordNodeResponse.md)
 - [AmICitedNGramsResponse](docs/AmICitedNGramsResponse.md)
 - [AmICitedObservedAd](docs/AmICitedObservedAd.md)
 - [AmICitedObservedAdsResponse](docs/AmICitedObservedAdsResponse.md)
 - [AmICitedObservedAdsTotals](docs/AmICitedObservedAdsTotals.md)
 - [AmICitedOnboardingIntegration](docs/AmICitedOnboardingIntegration.md)
 - [AmICitedOnboardingIntegrationsRequest](docs/AmICitedOnboardingIntegrationsRequest.md)
 - [AmICitedOpportunitiesResponse](docs/AmICitedOpportunitiesResponse.md)
 - [AmICitedOrderFrequencyBucket](docs/AmICitedOrderFrequencyBucket.md)
 - [AmICitedOrderSizeBucket](docs/AmICitedOrderSizeBucket.md)
 - [AmICitedOrganicLiftChannelDay](docs/AmICitedOrganicLiftChannelDay.md)
 - [AmICitedOrganicLiftDay](docs/AmICitedOrganicLiftDay.md)
 - [AmICitedPageReadinessResponse](docs/AmICitedPageReadinessResponse.md)
 - [AmICitedPaidGapCoverageResponse](docs/AmICitedPaidGapCoverageResponse.md)
 - [AmICitedPaidGapCurrencyResponse](docs/AmICitedPaidGapCurrencyResponse.md)
 - [AmICitedPaidGapDateRangeResponse](docs/AmICitedPaidGapDateRangeResponse.md)
 - [AmICitedPaidGapRowResponse](docs/AmICitedPaidGapRowResponse.md)
 - [AmICitedPaidGapThresholdsResponse](docs/AmICitedPaidGapThresholdsResponse.md)
 - [AmICitedPaidGapsResponse](docs/AmICitedPaidGapsResponse.md)
 - [AmICitedPaidKeywordPagePairResponse](docs/AmICitedPaidKeywordPagePairResponse.md)
 - [AmICitedPaidKeywordPagePairsDateRangeResponse](docs/AmICitedPaidKeywordPagePairsDateRangeResponse.md)
 - [AmICitedPaidKeywordPagePairsResponse](docs/AmICitedPaidKeywordPagePairsResponse.md)
 - [AmICitedPaidOrganicLift](docs/AmICitedPaidOrganicLift.md)
 - [AmICitedPendingMartPartitionResponse](docs/AmICitedPendingMartPartitionResponse.md)
 - [AmICitedPeriodAlignment](docs/AmICitedPeriodAlignment.md)
 - [AmICitedPlatform](docs/AmICitedPlatform.md)
 - [AmICitedPlatformConnectionResponse](docs/AmICitedPlatformConnectionResponse.md)
 - [AmICitedPlatformConnectionUpsertRequest](docs/AmICitedPlatformConnectionUpsertRequest.md)
 - [AmICitedPlatformConnectionsResponse](docs/AmICitedPlatformConnectionsResponse.md)
 - [AmICitedPlatformCoverageResponse](docs/AmICitedPlatformCoverageResponse.md)
 - [AmICitedPlatformEntry](docs/AmICitedPlatformEntry.md)
 - [AmICitedPlatformPath](docs/AmICitedPlatformPath.md)
 - [AmICitedPlatformPreviewCard](docs/AmICitedPlatformPreviewCard.md)
 - [AmICitedPlatformPreviewHeadline](docs/AmICitedPlatformPreviewHeadline.md)
 - [AmICitedPlatformPreviewHour](docs/AmICitedPlatformPreviewHour.md)
 - [AmICitedPlatformPreviewRow](docs/AmICitedPlatformPreviewRow.md)
 - [AmICitedPlatformPreviewsResponse](docs/AmICitedPlatformPreviewsResponse.md)
 - [AmICitedPlatformSyncState](docs/AmICitedPlatformSyncState.md)
 - [AmICitedPlatformSyncStatusResponse](docs/AmICitedPlatformSyncStatusResponse.md)
 - [AmICitedPromptArticleItem](docs/AmICitedPromptArticleItem.md)
 - [AmICitedPromptArticlesResponse](docs/AmICitedPromptArticlesResponse.md)
 - [AmICitedPromptBrand](docs/AmICitedPromptBrand.md)
 - [AmICitedPromptBulkCountryRequest](docs/AmICitedPromptBulkCountryRequest.md)
 - [AmICitedPromptBulkCountryResponse](docs/AmICitedPromptBulkCountryResponse.md)
 - [AmICitedPromptBulkCreateRequest](docs/AmICitedPromptBulkCreateRequest.md)
 - [AmICitedPromptBulkDeleteRequest](docs/AmICitedPromptBulkDeleteRequest.md)
 - [AmICitedPromptBulkLookupRequest](docs/AmICitedPromptBulkLookupRequest.md)
 - [AmICitedPromptBulkProvidersRequest](docs/AmICitedPromptBulkProvidersRequest.md)
 - [AmICitedPromptBulkReprocessRequest](docs/AmICitedPromptBulkReprocessRequest.md)
 - [AmICitedPromptBulkReprocessResponse](docs/AmICitedPromptBulkReprocessResponse.md)
 - [AmICitedPromptBulkResultResponse](docs/AmICitedPromptBulkResultResponse.md)
 - [AmICitedPromptBulkScheduleRequest](docs/AmICitedPromptBulkScheduleRequest.md)
 - [AmICitedPromptBulkTagRequest](docs/AmICitedPromptBulkTagRequest.md)
 - [AmICitedPromptCompetitorRank](docs/AmICitedPromptCompetitorRank.md)
 - [AmICitedPromptCreateRequest](docs/AmICitedPromptCreateRequest.md)
 - [AmICitedPromptDetailBrand](docs/AmICitedPromptDetailBrand.md)
 - [AmICitedPromptDetailInfo](docs/AmICitedPromptDetailInfo.md)
 - [AmICitedPromptDetailMention](docs/AmICitedPromptDetailMention.md)
 - [AmICitedPromptDetailResponse](docs/AmICitedPromptDetailResponse.md)
 - [AmICitedPromptDetailResponseEntry](docs/AmICitedPromptDetailResponseEntry.md)
 - [AmICitedPromptDetailSource](docs/AmICitedPromptDetailSource.md)
 - [AmICitedPromptDetailTotals](docs/AmICitedPromptDetailTotals.md)
 - [AmICitedPromptDetailTrend](docs/AmICitedPromptDetailTrend.md)
 - [AmICitedPromptEngine](docs/AmICitedPromptEngine.md)
 - [AmICitedPromptExportCsvRequest](docs/AmICitedPromptExportCsvRequest.md)
 - [AmICitedPromptExportResponse](docs/AmICitedPromptExportResponse.md)
 - [AmICitedPromptFanOutSuggestion](docs/AmICitedPromptFanOutSuggestion.md)
 - [AmICitedPromptFanOutSuggestionsResponse](docs/AmICitedPromptFanOutSuggestionsResponse.md)
 - [AmICitedPromptGenerateRequest](docs/AmICitedPromptGenerateRequest.md)
 - [AmICitedPromptListResponse](docs/AmICitedPromptListResponse.md)
 - [AmICitedPromptMetricRow](docs/AmICitedPromptMetricRow.md)
 - [AmICitedPromptReprocessResponse](docs/AmICitedPromptReprocessResponse.md)
 - [AmICitedPromptResponse](docs/AmICitedPromptResponse.md)
 - [AmICitedPromptResponseHistoryResponse](docs/AmICitedPromptResponseHistoryResponse.md)
 - [AmICitedPromptResponseRun](docs/AmICitedPromptResponseRun.md)
 - [AmICitedPromptSchedule](docs/AmICitedPromptSchedule.md)
 - [AmICitedPromptSourceSignalComparison](docs/AmICitedPromptSourceSignalComparison.md)
 - [AmICitedPromptSourceSignalCoverage](docs/AmICitedPromptSourceSignalCoverage.md)
 - [AmICitedPromptSourceSignalRow](docs/AmICitedPromptSourceSignalRow.md)
 - [AmICitedPromptSourceSignalSource](docs/AmICitedPromptSourceSignalSource.md)
 - [AmICitedPromptSourceUnmeasured](docs/AmICitedPromptSourceUnmeasured.md)
 - [AmICitedPromptStat](docs/AmICitedPromptStat.md)
 - [AmICitedPromptStatus](docs/AmICitedPromptStatus.md)
 - [AmICitedPromptSuggestionListResponse](docs/AmICitedPromptSuggestionListResponse.md)
 - [AmICitedPromptSuggestionRecordRequest](docs/AmICitedPromptSuggestionRecordRequest.md)
 - [AmICitedPromptSuggestionResponse](docs/AmICitedPromptSuggestionResponse.md)
 - [AmICitedPromptSuggestionsResponse](docs/AmICitedPromptSuggestionsResponse.md)
 - [AmICitedPromptTrendProvider](docs/AmICitedPromptTrendProvider.md)
 - [AmICitedPromptTrendSeries](docs/AmICitedPromptTrendSeries.md)
 - [AmICitedPromptUpdateRequest](docs/AmICitedPromptUpdateRequest.md)
 - [AmICitedPromptsMetricsResponse](docs/AmICitedPromptsMetricsResponse.md)
 - [AmICitedPromptsStats](docs/AmICitedPromptsStats.md)
 - [AmICitedProviderCitationRateResponse](docs/AmICitedProviderCitationRateResponse.md)
 - [AmICitedProviderListResponse](docs/AmICitedProviderListResponse.md)
 - [AmICitedProviderResponse](docs/AmICitedProviderResponse.md)
 - [AmICitedProviderSourcesResponse](docs/AmICitedProviderSourcesResponse.md)
 - [AmICitedPublicArticlePrompt](docs/AmICitedPublicArticlePrompt.md)
 - [AmICitedPublicArticleResponse](docs/AmICitedPublicArticleResponse.md)
 - [AmICitedQuadrantAxesResponse](docs/AmICitedQuadrantAxesResponse.md)
 - [AmICitedQuadrantDateRangeResponse](docs/AmICitedQuadrantDateRangeResponse.md)
 - [AmICitedQuadrantPointResponse](docs/AmICitedQuadrantPointResponse.md)
 - [AmICitedQuadrantResponse](docs/AmICitedQuadrantResponse.md)
 - [AmICitedQuadrantSplitResponse](docs/AmICitedQuadrantSplitResponse.md)
 - [AmICitedQueryCoverageDateRangeResponse](docs/AmICitedQueryCoverageDateRangeResponse.md)
 - [AmICitedQueryCoverageResponse](docs/AmICitedQueryCoverageResponse.md)
 - [AmICitedQueryCoverageRowResponse](docs/AmICitedQueryCoverageRowResponse.md)
 - [AmICitedQueryCoverageSummaryResponse](docs/AmICitedQueryCoverageSummaryResponse.md)
 - [AmICitedQueryFanOutRunRequest](docs/AmICitedQueryFanOutRunRequest.md)
 - [AmICitedQueryFanOutRunResponse](docs/AmICitedQueryFanOutRunResponse.md)
 - [AmICitedRankedKeywordMonthlySearchResponse](docs/AmICitedRankedKeywordMonthlySearchResponse.md)
 - [AmICitedRankedKeywordResponse](docs/AmICitedRankedKeywordResponse.md)
 - [AmICitedRankedKeywordsRequest](docs/AmICitedRankedKeywordsRequest.md)
 - [AmICitedRankedKeywordsResponse](docs/AmICitedRankedKeywordsResponse.md)
 - [AmICitedReceivedReportScheduleListResponse](docs/AmICitedReceivedReportScheduleListResponse.md)
 - [AmICitedReceivedReportScheduleResponse](docs/AmICitedReceivedReportScheduleResponse.md)
 - [AmICitedRecentMention](docs/AmICitedRecentMention.md)
 - [AmICitedReportDateRangeResponse](docs/AmICitedReportDateRangeResponse.md)
 - [AmICitedReportHealthResponse](docs/AmICitedReportHealthResponse.md)
 - [AmICitedReportScheduleCreateRequest](docs/AmICitedReportScheduleCreateRequest.md)
 - [AmICitedReportScheduleListResponse](docs/AmICitedReportScheduleListResponse.md)
 - [AmICitedReportScheduleResponse](docs/AmICitedReportScheduleResponse.md)
 - [AmICitedReportScheduleSendResponse](docs/AmICitedReportScheduleSendResponse.md)
 - [AmICitedReportScheduleUpdateRequest](docs/AmICitedReportScheduleUpdateRequest.md)
 - [AmICitedResponseAd](docs/AmICitedResponseAd.md)
 - [AmICitedResponseProduct](docs/AmICitedResponseProduct.md)
 - [AmICitedRevenueBucket](docs/AmICitedRevenueBucket.md)
 - [AmICitedSearchLengthResponse](docs/AmICitedSearchLengthResponse.md)
 - [AmICitedSearchLengthRowResponse](docs/AmICitedSearchLengthRowResponse.md)
 - [AmICitedSegmentItem](docs/AmICitedSegmentItem.md)
 - [AmICitedSentimentAnswerBrand](docs/AmICitedSentimentAnswerBrand.md)
 - [AmICitedSentimentAnswerResponse](docs/AmICitedSentimentAnswerResponse.md)
 - [AmICitedSentimentBands](docs/AmICitedSentimentBands.md)
 - [AmICitedSentimentBrand](docs/AmICitedSentimentBrand.md)
 - [AmICitedSentimentBrandProduct](docs/AmICitedSentimentBrandProduct.md)
 - [AmICitedSentimentCompetitors](docs/AmICitedSentimentCompetitors.md)
 - [AmICitedSentimentCoverage](docs/AmICitedSentimentCoverage.md)
 - [AmICitedSentimentDay](docs/AmICitedSentimentDay.md)
 - [AmICitedSentimentMention](docs/AmICitedSentimentMention.md)
 - [AmICitedSentimentMentionsResponse](docs/AmICitedSentimentMentionsResponse.md)
 - [AmICitedSentimentOthers](docs/AmICitedSentimentOthers.md)
 - [AmICitedSentimentProvider](docs/AmICitedSentimentProvider.md)
 - [AmICitedSentimentResponse](docs/AmICitedSentimentResponse.md)
 - [AmICitedSeriesMeta](docs/AmICitedSeriesMeta.md)
 - [AmICitedSerpFeature](docs/AmICitedSerpFeature.md)
 - [AmICitedSerpFeatureEntry](docs/AmICitedSerpFeatureEntry.md)
 - [AmICitedSerpFeatures](docs/AmICitedSerpFeatures.md)
 - [AmICitedSetupStatusResponse](docs/AmICitedSetupStatusResponse.md)
 - [AmICitedShareOfSearchDateRangeResponse](docs/AmICitedShareOfSearchDateRangeResponse.md)
 - [AmICitedShareOfSearchPlatformResponse](docs/AmICitedShareOfSearchPlatformResponse.md)
 - [AmICitedShareOfSearchPointResponse](docs/AmICitedShareOfSearchPointResponse.md)
 - [AmICitedShareOfSearchResponse](docs/AmICitedShareOfSearchResponse.md)
 - [AmICitedShareOfSearchSeriesResponse](docs/AmICitedShareOfSearchSeriesResponse.md)
 - [AmICitedShoppingDay](docs/AmICitedShoppingDay.md)
 - [AmICitedShoppingMetricsResponse](docs/AmICitedShoppingMetricsResponse.md)
 - [AmICitedShoppingProduct](docs/AmICitedShoppingProduct.md)
 - [AmICitedShoppingProductPrompt](docs/AmICitedShoppingProductPrompt.md)
 - [AmICitedShoppingSeller](docs/AmICitedShoppingSeller.md)
 - [AmICitedShoppingTotals](docs/AmICitedShoppingTotals.md)
 - [AmICitedSiteHealthRunRequest](docs/AmICitedSiteHealthRunRequest.md)
 - [AmICitedSiteHealthRunResponse](docs/AmICitedSiteHealthRunResponse.md)
 - [AmICitedSiteOperatorRowResponse](docs/AmICitedSiteOperatorRowResponse.md)
 - [AmICitedSiteOperatorTimelineResponse](docs/AmICitedSiteOperatorTimelineResponse.md)
 - [AmICitedSiteOperatorsResponse](docs/AmICitedSiteOperatorsResponse.md)
 - [AmICitedSiteTimelineOthersResponse](docs/AmICitedSiteTimelineOthersResponse.md)
 - [AmICitedSiteTimelineSeriesResponse](docs/AmICitedSiteTimelineSeriesResponse.md)
 - [AmICitedSourceDetailPage](docs/AmICitedSourceDetailPage.md)
 - [AmICitedSourceDetailResponse](docs/AmICitedSourceDetailResponse.md)
 - [AmICitedSourceDetailResponseRow](docs/AmICitedSourceDetailResponseRow.md)
 - [AmICitedSourceDomainRow](docs/AmICitedSourceDomainRow.md)
 - [AmICitedSourceDomainSeries](docs/AmICitedSourceDomainSeries.md)
 - [AmICitedSourceFreshness](docs/AmICitedSourceFreshness.md)
 - [AmICitedSourceGroupsResponse](docs/AmICitedSourceGroupsResponse.md)
 - [AmICitedSourceListResponse](docs/AmICitedSourceListResponse.md)
 - [AmICitedSourceProviderSeries](docs/AmICitedSourceProviderSeries.md)
 - [AmICitedSourceResponse](docs/AmICitedSourceResponse.md)
 - [AmICitedSourceSubredditRow](docs/AmICitedSourceSubredditRow.md)
 - [AmICitedSourceUrlRow](docs/AmICitedSourceUrlRow.md)
 - [AmICitedSourceUrlSeries](docs/AmICitedSourceUrlSeries.md)
 - [AmICitedSourceUrlsResponse](docs/AmICitedSourceUrlsResponse.md)
 - [AmICitedSourceWebVitals](docs/AmICitedSourceWebVitals.md)
 - [AmICitedSourcesMetricsResponse](docs/AmICitedSourcesMetricsResponse.md)
 - [AmICitedSourcesStats](docs/AmICitedSourcesStats.md)
 - [AmICitedSpendBucketEffectiveness](docs/AmICitedSpendBucketEffectiveness.md)
 - [AmICitedSpendReconciliation](docs/AmICitedSpendReconciliation.md)
 - [AmICitedStrikingDistanceBandResponse](docs/AmICitedStrikingDistanceBandResponse.md)
 - [AmICitedStrikingDistanceDateRangeResponse](docs/AmICitedStrikingDistanceDateRangeResponse.md)
 - [AmICitedStrikingDistanceEngineResponse](docs/AmICitedStrikingDistanceEngineResponse.md)
 - [AmICitedStrikingDistanceMoneyResponse](docs/AmICitedStrikingDistanceMoneyResponse.md)
 - [AmICitedStrikingDistancePageResponse](docs/AmICitedStrikingDistancePageResponse.md)
 - [AmICitedStrikingDistanceQueryResponse](docs/AmICitedStrikingDistanceQueryResponse.md)
 - [AmICitedStrikingDistanceResponse](docs/AmICitedStrikingDistanceResponse.md)
 - [AmICitedStrikingDistanceUpsideResponse](docs/AmICitedStrikingDistanceUpsideResponse.md)
 - [AmICitedSubLabelCost](docs/AmICitedSubLabelCost.md)
 - [AmICitedSyncReadinessResponse](docs/AmICitedSyncReadinessResponse.md)
 - [AmICitedTagCreateRequest](docs/AmICitedTagCreateRequest.md)
 - [AmICitedTagResponse](docs/AmICitedTagResponse.md)
 - [AmICitedTagUpdateRequest](docs/AmICitedTagUpdateRequest.md)
 - [AmICitedTimeToNth](docs/AmICitedTimeToNth.md)
 - [AmICitedTopDomainEntry](docs/AmICitedTopDomainEntry.md)
 - [AmICitedTopDomainsResponse](docs/AmICitedTopDomainsResponse.md)
 - [AmICitedTopSource](docs/AmICitedTopSource.md)
 - [AmICitedTrafficChannelRow](docs/AmICitedTrafficChannelRow.md)
 - [AmICitedTrafficPageTypeRow](docs/AmICitedTrafficPageTypeRow.md)
 - [AmICitedTrafficScopeSeries](docs/AmICitedTrafficScopeSeries.md)
 - [AmICitedTrafficSegmentRow](docs/AmICitedTrafficSegmentRow.md)
 - [AmICitedTrafficSeriesPoint](docs/AmICitedTrafficSeriesPoint.md)
 - [AmICitedTrafficSeriesResponse](docs/AmICitedTrafficSeriesResponse.md)
 - [AmICitedTrafficSourcePoint](docs/AmICitedTrafficSourcePoint.md)
 - [AmICitedTrafficSourcesResponse](docs/AmICitedTrafficSourcesResponse.md)
 - [AmICitedTransitionTiming](docs/AmICitedTransitionTiming.md)
 - [AmICitedUnifiedKeywordBrandSplitResponse](docs/AmICitedUnifiedKeywordBrandSplitResponse.md)
 - [AmICitedUnifiedKeywordIntentBucket](docs/AmICitedUnifiedKeywordIntentBucket.md)
 - [AmICitedUnifiedKeywordMoneyResponse](docs/AmICitedUnifiedKeywordMoneyResponse.md)
 - [AmICitedUnifiedKeywordOrganicMetricsResponse](docs/AmICitedUnifiedKeywordOrganicMetricsResponse.md)
 - [AmICitedUnifiedKeywordOrganicTotalsResponse](docs/AmICitedUnifiedKeywordOrganicTotalsResponse.md)
 - [AmICitedUnifiedKeywordPlatformResponse](docs/AmICitedUnifiedKeywordPlatformResponse.md)
 - [AmICitedUnifiedKeywordResponse](docs/AmICitedUnifiedKeywordResponse.md)
 - [AmICitedUnifiedKeywordSourceFreshnessResponse](docs/AmICitedUnifiedKeywordSourceFreshnessResponse.md)
 - [AmICitedUnifiedKeywordsResponse](docs/AmICitedUnifiedKeywordsResponse.md)
 - [AmICitedUnifiedOrganicResponse](docs/AmICitedUnifiedOrganicResponse.md)
 - [AmICitedUnifiedPageMoneyResponse](docs/AmICitedUnifiedPageMoneyResponse.md)
 - [AmICitedUnifiedPageOrganicResponse](docs/AmICitedUnifiedPageOrganicResponse.md)
 - [AmICitedUnifiedPagePaidResponse](docs/AmICitedUnifiedPagePaidResponse.md)
 - [AmICitedUnifiedPageResponse](docs/AmICitedUnifiedPageResponse.md)
 - [AmICitedUnifiedPageValueFigureResponse](docs/AmICitedUnifiedPageValueFigureResponse.md)
 - [AmICitedUnifiedPagesDateRangeResponse](docs/AmICitedUnifiedPagesDateRangeResponse.md)
 - [AmICitedUnifiedPagesPlatformResponse](docs/AmICitedUnifiedPagesPlatformResponse.md)
 - [AmICitedUnifiedPagesResponse](docs/AmICitedUnifiedPagesResponse.md)
 - [AmICitedUnifiedPaidResponse](docs/AmICitedUnifiedPaidResponse.md)
 - [AmICitedUsageFeatureResponse](docs/AmICitedUsageFeatureResponse.md)
 - [AmICitedUsageResponse](docs/AmICitedUsageResponse.md)
 - [AmICitedValueBySequence](docs/AmICitedValueBySequence.md)
 - [AmICitedWaterfallBucketResponse](docs/AmICitedWaterfallBucketResponse.md)
 - [AmICitedWaterfallChannelResponse](docs/AmICitedWaterfallChannelResponse.md)
 - [AmICitedWaterfallContributorResponse](docs/AmICitedWaterfallContributorResponse.md)
 - [AmICitedWaterfallPeriodResponse](docs/AmICitedWaterfallPeriodResponse.md)
 - [AmICitedWatermarkDetectionRunResponse](docs/AmICitedWatermarkDetectionRunResponse.md)
 - [AmICitedWatermarkRemovalRunResponse](docs/AmICitedWatermarkRemovalRunResponse.md)
 - [AmICitedWatermarkRunRequest](docs/AmICitedWatermarkRunRequest.md)
 - [AmICitedWebDataHealthCheckResponse](docs/AmICitedWebDataHealthCheckResponse.md)
 - [AmICitedWebDataHealthResponse](docs/AmICitedWebDataHealthResponse.md)
 - [AmICitedWeekdayEffectiveness](docs/AmICitedWeekdayEffectiveness.md)
 - [AmICitedWeeklyAgentResponse](docs/AmICitedWeeklyAgentResponse.md)
 - [AmICitedWeeklyAgentRunResponse](docs/AmICitedWeeklyAgentRunResponse.md)
 - [AmICitedWeeklyReturningShare](docs/AmICitedWeeklyReturningShare.md)
 - [AmICitedWorkspaceOverviewResponse](docs/AmICitedWorkspaceOverviewResponse.md)
 - [AnchorSearchAnalysisRequest](docs/AnchorSearchAnalysisRequest.md)
 - [AnchorSearchAnalysisResponse](docs/AnchorSearchAnalysisResponse.md)
 - [AnchorSearchBin](docs/AnchorSearchBin.md)
 - [AnchorSearchCorrelations](docs/AnchorSearchCorrelations.md)
 - [AnchorSearchCoverage](docs/AnchorSearchCoverage.md)
 - [AnchorSearchDensity](docs/AnchorSearchDensity.md)
 - [AnchorSearchDensityCell](docs/AnchorSearchDensityCell.md)
 - [AnchorSearchDensitySeries](docs/AnchorSearchDensitySeries.md)
 - [AnchorSearchGraphSnapshot](docs/AnchorSearchGraphSnapshot.md)
 - [AnchorSearchLinkScope](docs/AnchorSearchLinkScope.md)
 - [AnchorSearchMatchMode](docs/AnchorSearchMatchMode.md)
 - [AnchorSearchMetricPeriod](docs/AnchorSearchMetricPeriod.md)
 - [AnchorSearchRow](docs/AnchorSearchRow.md)
 - [AnchorSearchRows](docs/AnchorSearchRows.md)
 - [AnchorSearchScatter](docs/AnchorSearchScatter.md)
 - [AnchorSearchScope](docs/AnchorSearchScope.md)
 - [AnchorSearchSort](docs/AnchorSearchSort.md)
 - [AnchorSearchSummary](docs/AnchorSearchSummary.md)
 - [AnchorType](docs/AnchorType.md)
 - [AnchorUseSchema](docs/AnchorUseSchema.md)
 - [AnnotationBehaviourDailyResponse](docs/AnnotationBehaviourDailyResponse.md)
 - [AnnotationBehaviourMetricResponse](docs/AnnotationBehaviourMetricResponse.md)
 - [AnnotationBehaviourResponse](docs/AnnotationBehaviourResponse.md)
 - [AnnotationBulkAction](docs/AnnotationBulkAction.md)
 - [AnnotationBulkRequest](docs/AnnotationBulkRequest.md)
 - [AnnotationBulkResponse](docs/AnnotationBulkResponse.md)
 - [AnnotationBulkSkippedResponse](docs/AnnotationBulkSkippedResponse.md)
 - [AnnotationCategory](docs/AnnotationCategory.md)
 - [AnnotationCheckpointResponse](docs/AnnotationCheckpointResponse.md)
 - [AnnotationCheckpointUpsertRequest](docs/AnnotationCheckpointUpsertRequest.md)
 - [AnnotationCloseRequest](docs/AnnotationCloseRequest.md)
 - [AnnotationClosureVerdict](docs/AnnotationClosureVerdict.md)
 - [AnnotationCreateRequest](docs/AnnotationCreateRequest.md)
 - [AnnotationDeleteRequest](docs/AnnotationDeleteRequest.md)
 - [AnnotationDetailResponse](docs/AnnotationDetailResponse.md)
 - [AnnotationEvaluationResponse](docs/AnnotationEvaluationResponse.md)
 - [AnnotationExpectationResponse](docs/AnnotationExpectationResponse.md)
 - [AnnotationExpectationUpsertRequest](docs/AnnotationExpectationUpsertRequest.md)
 - [AnnotationListResponse](docs/AnnotationListResponse.md)
 - [AnnotationMetricRegistryResponse](docs/AnnotationMetricRegistryResponse.md)
 - [AnnotationMetricResponse](docs/AnnotationMetricResponse.md)
 - [AnnotationOutcome](docs/AnnotationOutcome.md)
 - [AnnotationOverlayCheckpointResponse](docs/AnnotationOverlayCheckpointResponse.md)
 - [AnnotationOverlayItemResponse](docs/AnnotationOverlayItemResponse.md)
 - [AnnotationOverlayResponse](docs/AnnotationOverlayResponse.md)
 - [AnnotationOverviewResponse](docs/AnnotationOverviewResponse.md)
 - [AnnotationProgressCheckpointResponse](docs/AnnotationProgressCheckpointResponse.md)
 - [AnnotationProgressDailyPointResponse](docs/AnnotationProgressDailyPointResponse.md)
 - [AnnotationProgressProjectionResponse](docs/AnnotationProgressProjectionResponse.md)
 - [AnnotationProgressResponse](docs/AnnotationProgressResponse.md)
 - [AnnotationProgressRowResponse](docs/AnnotationProgressRowResponse.md)
 - [AnnotationRef](docs/AnnotationRef.md)
 - [AnnotationReportDailyPointResponse](docs/AnnotationReportDailyPointResponse.md)
 - [AnnotationReportLedgerResponse](docs/AnnotationReportLedgerResponse.md)
 - [AnnotationReportLedgerRowResponse](docs/AnnotationReportLedgerRowResponse.md)
 - [AnnotationReportRollupBucketResponse](docs/AnnotationReportRollupBucketResponse.md)
 - [AnnotationReportRollupsResponse](docs/AnnotationReportRollupsResponse.md)
 - [AnnotationReportSummaryResponse](docs/AnnotationReportSummaryResponse.md)
 - [AnnotationResolveRequest](docs/AnnotationResolveRequest.md)
 - [AnnotationResult](docs/AnnotationResult.md)
 - [AnnotationScopeType](docs/AnnotationScopeType.md)
 - [AnnotationSort](docs/AnnotationSort.md)
 - [AnnotationSparklineDailyPointResponse](docs/AnnotationSparklineDailyPointResponse.md)
 - [AnnotationSparklineItemResponse](docs/AnnotationSparklineItemResponse.md)
 - [AnnotationSparklinesResponse](docs/AnnotationSparklinesResponse.md)
 - [AnnotationStatus](docs/AnnotationStatus.md)
 - [AnnotationSummaryResponse](docs/AnnotationSummaryResponse.md)
 - [AnnotationUpdateRequest](docs/AnnotationUpdateRequest.md)
 - [AnomaliesInsight](docs/AnomaliesInsight.md)
 - [AnomalyIncident](docs/AnomalyIncident.md)
 - [AnomalyPoint](docs/AnomalyPoint.md)
 - [ApiKeyBulkDeleteRequest](docs/ApiKeyBulkDeleteRequest.md)
 - [ApiKeyBulkUpdateItem](docs/ApiKeyBulkUpdateItem.md)
 - [ApiKeyBulkUpdateRequest](docs/ApiKeyBulkUpdateRequest.md)
 - [ApiKeyCreateRequest](docs/ApiKeyCreateRequest.md)
 - [ApiKeyResponse](docs/ApiKeyResponse.md)
 - [ApiKeySearchRequest](docs/ApiKeySearchRequest.md)
 - [ApiKeyUpdateRequest](docs/ApiKeyUpdateRequest.md)
 - [AppDomainAmicitedAnchorSearchModelsSortOrder](docs/AppDomainAmicitedAnchorSearchModelsSortOrder.md)
 - [AppDomainAmicitedAnnotationMetricsRegistryMetricChannel](docs/AppDomainAmicitedAnnotationMetricsRegistryMetricChannel.md)
 - [AppDomainAmicitedAnnotationMetricsRegistryMetricUnit](docs/AppDomainAmicitedAnnotationMetricsRegistryMetricUnit.md)
 - [AppDomainAmicitedAnnotationsEnumsMetricChannel](docs/AppDomainAmicitedAnnotationsEnumsMetricChannel.md)
 - [AppDomainAmicitedAnnotationsEnumsMetricUnit](docs/AppDomainAmicitedAnnotationsEnumsMetricUnit.md)
 - [AppDomainAmicitedKeywordWarehouseModelsSortOrder](docs/AppDomainAmicitedKeywordWarehouseModelsSortOrder.md)
 - [AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend](docs/AppPresentationSchemasResponsesAmicitedEshopAssortmentAmICitedEshopProductTrend.md)
 - [AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend](docs/AppPresentationSchemasResponsesAmicitedEshopProductTrendsAmICitedEshopProductTrend.md)
 - [AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema](docs/AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md)
 - [AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema](docs/AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema.md)
 - [AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries](docs/AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.md)
 - [AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries](docs/AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.md)
 - [AppUrlInput](docs/AppUrlInput.md)
 - [AppUrlOutput](docs/AppUrlOutput.md)
 - [ApplyImprovedPromptRequest](docs/ApplyImprovedPromptRequest.md)
 - [ArticleExportFormat](docs/ArticleExportFormat.md)
 - [AsanaProjectResponse](docs/AsanaProjectResponse.md)
 - [AsanaTaskResponse](docs/AsanaTaskResponse.md)
 - [AsanaUserResponse](docs/AsanaUserResponse.md)
 - [AsanaWorkspaceResponse](docs/AsanaWorkspaceResponse.md)
 - [AspecRatio](docs/AspecRatio.md)
 - [AttributionRealityDayResponse](docs/AttributionRealityDayResponse.md)
 - [AttributionRealityResponse](docs/AttributionRealityResponse.md)
 - [Audience](docs/Audience.md)
 - [AuditErrorPagesOverviewResponse](docs/AuditErrorPagesOverviewResponse.md)
 - [AuditOverviewResponse](docs/AuditOverviewResponse.md)
 - [AuthorityFlowResponse](docs/AuthorityFlowResponse.md)
 - [AuthorityFlowRowSchema](docs/AuthorityFlowRowSchema.md)
 - [AuthorityScope](docs/AuthorityScope.md)
 - [AuthorityScopeFilter](docs/AuthorityScopeFilter.md)
 - [AuthoritySort](docs/AuthoritySort.md)
 - [AuthorityState](docs/AuthorityState.md)
 - [AutoRechargeSettingsRequest](docs/AutoRechargeSettingsRequest.md)
 - [AvailableModelsResponse](docs/AvailableModelsResponse.md)
 - [AvatarChip](docs/AvatarChip.md)
 - [AvgPositionsValue](docs/AvgPositionsValue.md)
 - [BacklinkBulkAction](docs/BacklinkBulkAction.md)
 - [BacklinkBulkActionRequest](docs/BacklinkBulkActionRequest.md)
 - [BacklinkBulkActionResponse](docs/BacklinkBulkActionResponse.md)
 - [BacklinkBulkCreateRequest](docs/BacklinkBulkCreateRequest.md)
 - [BacklinkBulkCreateResponse](docs/BacklinkBulkCreateResponse.md)
 - [BacklinkBulkFailureSchema](docs/BacklinkBulkFailureSchema.md)
 - [BacklinkChange](docs/BacklinkChange.md)
 - [BacklinkCheckSchema](docs/BacklinkCheckSchema.md)
 - [BacklinkChecksResponse](docs/BacklinkChecksResponse.md)
 - [BacklinkCreateRequest](docs/BacklinkCreateRequest.md)
 - [BacklinkDailyStatusResponse](docs/BacklinkDailyStatusResponse.md)
 - [BacklinkDayStatusSchema](docs/BacklinkDayStatusSchema.md)
 - [BacklinkFetchMethod](docs/BacklinkFetchMethod.md)
 - [BacklinkIdsResponse](docs/BacklinkIdsResponse.md)
 - [BacklinkIssue](docs/BacklinkIssue.md)
 - [BacklinkLinkTypeFilter](docs/BacklinkLinkTypeFilter.md)
 - [BacklinkListResponse](docs/BacklinkListResponse.md)
 - [BacklinkOrganicTimeseriesResponse](docs/BacklinkOrganicTimeseriesResponse.md)
 - [BacklinkSchema](docs/BacklinkSchema.md)
 - [BacklinkSort](docs/BacklinkSort.md)
 - [BacklinkSortOrder](docs/BacklinkSortOrder.md)
 - [BacklinkSourceKeywordSchema](docs/BacklinkSourceKeywordSchema.md)
 - [BacklinkSourceMetricsRefreshResponse](docs/BacklinkSourceMetricsRefreshResponse.md)
 - [BacklinkSourceMetricsResponse](docs/BacklinkSourceMetricsResponse.md)
 - [BacklinkSourceMetricsSummarySchema](docs/BacklinkSourceMetricsSummarySchema.md)
 - [BacklinkStatisticsDaySchema](docs/BacklinkStatisticsDaySchema.md)
 - [BacklinkStatisticsResponse](docs/BacklinkStatisticsResponse.md)
 - [BacklinkStatisticsSegmentSchema](docs/BacklinkStatisticsSegmentSchema.md)
 - [BacklinkStatisticsTotalsSchema](docs/BacklinkStatisticsTotalsSchema.md)
 - [BacklinkStatus](docs/BacklinkStatus.md)
 - [BacklinkStatusHistoryDaySchema](docs/BacklinkStatusHistoryDaySchema.md)
 - [BacklinkStatusHistoryResponse](docs/BacklinkStatusHistoryResponse.md)
 - [BacklinkSummarySchema](docs/BacklinkSummarySchema.md)
 - [BacklinkTrafficItemSchema](docs/BacklinkTrafficItemSchema.md)
 - [BacklinkTrafficPointSchema](docs/BacklinkTrafficPointSchema.md)
 - [BacklinkTrafficResponse](docs/BacklinkTrafficResponse.md)
 - [BacklinkTrafficTotalsItemSchema](docs/BacklinkTrafficTotalsItemSchema.md)
 - [BacklinkTrafficTotalsResponse](docs/BacklinkTrafficTotalsResponse.md)
 - [BacklinkUpdateRequest](docs/BacklinkUpdateRequest.md)
 - [BaseFoundationModel](docs/BaseFoundationModel.md)
 - [BaseModel](docs/BaseModel.md)
 - [BaselineValue](docs/BaselineValue.md)
 - [BatchImpactItemSchema](docs/BatchImpactItemSchema.md)
 - [BatchWindowResultSchema](docs/BatchWindowResultSchema.md)
 - [BatchWindowStatus](docs/BatchWindowStatus.md)
 - [BillingProvider](docs/BillingProvider.md)
 - [BingWMTBatchURLSubmissionRequest](docs/BingWMTBatchURLSubmissionRequest.md)
 - [BingWMTCrawlIssueResponse](docs/BingWMTCrawlIssueResponse.md)
 - [BingWMTCrawlIssuesResponse](docs/BingWMTCrawlIssuesResponse.md)
 - [BingWMTCrawlStatsItemResponse](docs/BingWMTCrawlStatsItemResponse.md)
 - [BingWMTCrawlStatsResponse](docs/BingWMTCrawlStatsResponse.md)
 - [BingWMTDailyMetricsResponse](docs/BingWMTDailyMetricsResponse.md)
 - [BingWMTGroupedResponse](docs/BingWMTGroupedResponse.md)
 - [BingWMTGroupedRowResponse](docs/BingWMTGroupedRowResponse.md)
 - [BingWMTMetricChangesResponse](docs/BingWMTMetricChangesResponse.md)
 - [BingWMTMetricsResponse](docs/BingWMTMetricsResponse.md)
 - [BingWMTOverviewResponse](docs/BingWMTOverviewResponse.md)
 - [BingWMTURLSubmissionQuotaResponse](docs/BingWMTURLSubmissionQuotaResponse.md)
 - [BingWMTURLSubmissionRequest](docs/BingWMTURLSubmissionRequest.md)
 - [BingWMTURLSubmissionResponse](docs/BingWMTURLSubmissionResponse.md)
 - [BoolChar](docs/BoolChar.md)
 - [BrandBookCompleteness](docs/BrandBookCompleteness.md)
 - [BrandBookLoadMode](docs/BrandBookLoadMode.md)
 - [BrandBookResponse](docs/BrandBookResponse.md)
 - [BrandBookSection](docs/BrandBookSection.md)
 - [BrandBookSectionCreateRequest](docs/BrandBookSectionCreateRequest.md)
 - [BrandBookSectionKind](docs/BrandBookSectionKind.md)
 - [BrandBookSectionSource](docs/BrandBookSectionSource.md)
 - [BrandBookSectionUpdateRequest](docs/BrandBookSectionUpdateRequest.md)
 - [BrandBookSectionVersion](docs/BrandBookSectionVersion.md)
 - [BrandBookSectionVersionSummary](docs/BrandBookSectionVersionSummary.md)
 - [BrandBookSkillResponse](docs/BrandBookSkillResponse.md)
 - [BrandBookSourceResponse](docs/BrandBookSourceResponse.md)
 - [BrandBookVersionsResponse](docs/BrandBookVersionsResponse.md)
 - [BrandCompetitorSchema](docs/BrandCompetitorSchema.md)
 - [BrandInsight](docs/BrandInsight.md)
 - [BrandOverrideAction](docs/BrandOverrideAction.md)
 - [BrandPoint](docs/BrandPoint.md)
 - [BrandPulse](docs/BrandPulse.md)
 - [BrandSegment](docs/BrandSegment.md)
 - [BrandingResponse](docs/BrandingResponse.md)
 - [BrandingUpdateRequest](docs/BrandingUpdateRequest.md)
 - [BrokenPageSchema](docs/BrokenPageSchema.md)
 - [BrokenPagesResponse](docs/BrokenPagesResponse.md)
 - [BuyerType](docs/BuyerType.md)
 - [CampaignBlock](docs/CampaignBlock.md)
 - [CampaignDiagnosticResponse](docs/CampaignDiagnosticResponse.md)
 - [CampaignDiagnosticsBoundaryResponse](docs/CampaignDiagnosticsBoundaryResponse.md)
 - [CampaignDiagnosticsCapabilityResponse](docs/CampaignDiagnosticsCapabilityResponse.md)
 - [CampaignDiagnosticsCountsResponse](docs/CampaignDiagnosticsCountsResponse.md)
 - [CampaignDiagnosticsMethodResponse](docs/CampaignDiagnosticsMethodResponse.md)
 - [CampaignDiagnosticsReachResponse](docs/CampaignDiagnosticsReachResponse.md)
 - [CampaignMatch](docs/CampaignMatch.md)
 - [CampaignRenderRequest](docs/CampaignRenderRequest.md)
 - [CampaignRenderResponse](docs/CampaignRenderResponse.md)
 - [CannibalizationDailyResponse](docs/CannibalizationDailyResponse.md)
 - [CannibalizationDateRangeResponse](docs/CannibalizationDateRangeResponse.md)
 - [CannibalizationDayCountResponse](docs/CannibalizationDayCountResponse.md)
 - [CannibalizationDetailResponse](docs/CannibalizationDetailResponse.md)
 - [CannibalizationQueriesResponse](docs/CannibalizationQueriesResponse.md)
 - [CannibalizationQueryResponse](docs/CannibalizationQueryResponse.md)
 - [CannibalizationQuerySummaryResponse](docs/CannibalizationQuerySummaryResponse.md)
 - [CannibalizationSort](docs/CannibalizationSort.md)
 - [CannibalizationStatus](docs/CannibalizationStatus.md)
 - [CannibalizationTrendResponse](docs/CannibalizationTrendResponse.md)
 - [CannibalizationUrlResponse](docs/CannibalizationUrlResponse.md)
 - [CanonicalDisagreesWithGoogleSchema](docs/CanonicalDisagreesWithGoogleSchema.md)
 - [CategoryType](docs/CategoryType.md)
 - [ChannelMetric](docs/ChannelMetric.md)
 - [ChannelResponseCurve](docs/ChannelResponseCurve.md)
 - [ChannelTestRequest](docs/ChannelTestRequest.md)
 - [ChannelTestResponse](docs/ChannelTestResponse.md)
 - [ChartSessionDurationResponse](docs/ChartSessionDurationResponse.md)
 - [ChartsFeedbackRequest](docs/ChartsFeedbackRequest.md)
 - [ChatGPTAdsAdCreateRequest](docs/ChatGPTAdsAdCreateRequest.md)
 - [ChatGPTAdsAdGroupCreateRequest](docs/ChatGPTAdsAdGroupCreateRequest.md)
 - [ChatGPTAdsAdGroupUpdateRequest](docs/ChatGPTAdsAdGroupUpdateRequest.md)
 - [ChatGPTAdsAdPreviewResponse](docs/ChatGPTAdsAdPreviewResponse.md)
 - [ChatGPTAdsAdUpdateRequest](docs/ChatGPTAdsAdUpdateRequest.md)
 - [ChatGPTAdsApiKeyCreateRequest](docs/ChatGPTAdsApiKeyCreateRequest.md)
 - [ChatGPTAdsBulkJobRequest](docs/ChatGPTAdsBulkJobRequest.md)
 - [ChatGPTAdsBulkOperation](docs/ChatGPTAdsBulkOperation.md)
 - [ChatGPTAdsCampaignCreateRequest](docs/ChatGPTAdsCampaignCreateRequest.md)
 - [ChatGPTAdsCampaignUpdateRequest](docs/ChatGPTAdsCampaignUpdateRequest.md)
 - [ChatGPTAdsCampaignsResponse](docs/ChatGPTAdsCampaignsResponse.md)
 - [ChatGPTAdsConnectionResponse](docs/ChatGPTAdsConnectionResponse.md)
 - [ChatGPTAdsContextHintsRequest](docs/ChatGPTAdsContextHintsRequest.md)
 - [ChatGPTAdsConversionEventsRequest](docs/ChatGPTAdsConversionEventsRequest.md)
 - [ChatGPTAdsConversionInsightsRequest](docs/ChatGPTAdsConversionInsightsRequest.md)
 - [ChatGPTAdsConversionInsightsResponse](docs/ChatGPTAdsConversionInsightsResponse.md)
 - [ChatGPTAdsCustomAudienceBidMultiplier](docs/ChatGPTAdsCustomAudienceBidMultiplier.md)
 - [ChatGPTAdsCustomAudienceCreateRequest](docs/ChatGPTAdsCustomAudienceCreateRequest.md)
 - [ChatGPTAdsCustomAudienceMembersRequest](docs/ChatGPTAdsCustomAudienceMembersRequest.md)
 - [ChatGPTAdsCustomAudienceMergeRequest](docs/ChatGPTAdsCustomAudienceMergeRequest.md)
 - [ChatGPTAdsCustomAudienceOperationResponse](docs/ChatGPTAdsCustomAudienceOperationResponse.md)
 - [ChatGPTAdsCustomAudienceReplaceRequest](docs/ChatGPTAdsCustomAudienceReplaceRequest.md)
 - [ChatGPTAdsCustomAudienceResponse](docs/ChatGPTAdsCustomAudienceResponse.md)
 - [ChatGPTAdsCustomAudienceUploadResponse](docs/ChatGPTAdsCustomAudienceUploadResponse.md)
 - [ChatGPTAdsCustomAudiencesResponse](docs/ChatGPTAdsCustomAudiencesResponse.md)
 - [ChatGPTAdsEntitiesResponse](docs/ChatGPTAdsEntitiesResponse.md)
 - [ChatGPTAdsEventSettingCreateRequest](docs/ChatGPTAdsEventSettingCreateRequest.md)
 - [ChatGPTAdsFeedProductsUpdateRequest](docs/ChatGPTAdsFeedProductsUpdateRequest.md)
 - [ChatGPTAdsHintSuggestion](docs/ChatGPTAdsHintSuggestion.md)
 - [ChatGPTAdsHintSuggestionsResponse](docs/ChatGPTAdsHintSuggestionsResponse.md)
 - [ChatGPTAdsInsightsRequest](docs/ChatGPTAdsInsightsRequest.md)
 - [ChatGPTAdsInsightsResponse](docs/ChatGPTAdsInsightsResponse.md)
 - [ChatGPTAdsPixelCreateRequest](docs/ChatGPTAdsPixelCreateRequest.md)
 - [ChatGPTAdsProductFilter](docs/ChatGPTAdsProductFilter.md)
 - [ChatGPTAdsProductSet](docs/ChatGPTAdsProductSet.md)
 - [ChatGPTAdsStatusRequest](docs/ChatGPTAdsStatusRequest.md)
 - [ChatStartResponse](docs/ChatStartResponse.md)
 - [ChatbotBulkDeleteRequest](docs/ChatbotBulkDeleteRequest.md)
 - [ChatbotBulkUpdateItem](docs/ChatbotBulkUpdateItem.md)
 - [ChatbotBulkUpdateRequest](docs/ChatbotBulkUpdateRequest.md)
 - [ChatbotCreateRequest](docs/ChatbotCreateRequest.md)
 - [ChatbotEmbedResponse](docs/ChatbotEmbedResponse.md)
 - [ChatbotId](docs/ChatbotId.md)
 - [ChatbotName](docs/ChatbotName.md)
 - [ChatbotResponse](docs/ChatbotResponse.md)
 - [ChatbotSearchRequest](docs/ChatbotSearchRequest.md)
 - [ChatbotStatus](docs/ChatbotStatus.md)
 - [ChatbotUpdateRequest](docs/ChatbotUpdateRequest.md)
 - [CheckpointStatus](docs/CheckpointStatus.md)
 - [CitationAnalysisResponse](docs/CitationAnalysisResponse.md)
 - [CitationReportListResponse](docs/CitationReportListResponse.md)
 - [CitationReportSummary](docs/CitationReportSummary.md)
 - [CitationSegment](docs/CitationSegment.md)
 - [CitedProspectSchema](docs/CitedProspectSchema.md)
 - [CitedProspectsResponse](docs/CitedProspectsResponse.md)
 - [ClarityCoverageResponse](docs/ClarityCoverageResponse.md)
 - [ClarityPageResponse](docs/ClarityPageResponse.md)
 - [ClaritySegmentResponse](docs/ClaritySegmentResponse.md)
 - [ClaritySignalResponse](docs/ClaritySignalResponse.md)
 - [ClaritySummaryResponse](docs/ClaritySummaryResponse.md)
 - [ClarityTrendPointResponse](docs/ClarityTrendPointResponse.md)
 - [ClickUpSpaceResponse](docs/ClickUpSpaceResponse.md)
 - [ClickUpWorkspaceResponse](docs/ClickUpWorkspaceResponse.md)
 - [ClientErrorReport](docs/ClientErrorReport.md)
 - [CmsConnectionResponse](docs/CmsConnectionResponse.md)
 - [CmsContentCreateRequest](docs/CmsContentCreateRequest.md)
 - [CmsContentGetRequest](docs/CmsContentGetRequest.md)
 - [CmsContentListRequest](docs/CmsContentListRequest.md)
 - [CmsContentPageResponse](docs/CmsContentPageResponse.md)
 - [CmsContentResponse](docs/CmsContentResponse.md)
 - [CmsPostTypeResponse](docs/CmsPostTypeResponse.md)
 - [CmsSourceUpdateRequest](docs/CmsSourceUpdateRequest.md)
 - [CmsTaxonomyTermResponse](docs/CmsTaxonomyTermResponse.md)
 - [CmsTaxonomyTermsRequest](docs/CmsTaxonomyTermsRequest.md)
 - [CmsWriteResponse](docs/CmsWriteResponse.md)
 - [CommerceManifestDetailSchema](docs/CommerceManifestDetailSchema.md)
 - [CommerceProtocolSchema](docs/CommerceProtocolSchema.md)
 - [CommonCrawlFootprintPointSchema](docs/CommonCrawlFootprintPointSchema.md)
 - [CommonCrawlHistoryEntrySchema](docs/CommonCrawlHistoryEntrySchema.md)
 - [CommonCrawlIndexSchema](docs/CommonCrawlIndexSchema.md)
 - [CommonCrawlLatestSchema](docs/CommonCrawlLatestSchema.md)
 - [CommonCrawlReachabilitySchema](docs/CommonCrawlReachabilitySchema.md)
 - [CommonCrawlSchema](docs/CommonCrawlSchema.md)
 - [CommunityImageGenerationsResponse](docs/CommunityImageGenerationsResponse.md)
 - [CompareCoverageRowSchema](docs/CompareCoverageRowSchema.md)
 - [CompareUrlRequest](docs/CompareUrlRequest.md)
 - [CompareUrlResponse](docs/CompareUrlResponse.md)
 - [ComparisonResponseAdsetEfficiencyItemResponse](docs/ComparisonResponseAdsetEfficiencyItemResponse.md)
 - [ComparisonResponseAttributionRealityDayResponse](docs/ComparisonResponseAttributionRealityDayResponse.md)
 - [ComparisonResponseDaypartingDayOfMonthResponse](docs/ComparisonResponseDaypartingDayOfMonthResponse.md)
 - [ComparisonResponseDaypartingHourResponse](docs/ComparisonResponseDaypartingHourResponse.md)
 - [ComparisonResponseDictStrUnionIntFloatNoneType](docs/ComparisonResponseDictStrUnionIntFloatNoneType.md)
 - [ComparisonResponseLinkedInPerformanceDayResponse](docs/ComparisonResponseLinkedInPerformanceDayResponse.md)
 - [ComparisonResponseMetaPerformanceDayResponse](docs/ComparisonResponseMetaPerformanceDayResponse.md)
 - [ComparisonResponseProfitTrueDayResponse](docs/ComparisonResponseProfitTrueDayResponse.md)
 - [ComparisonResponseSaturationDayResponse](docs/ComparisonResponseSaturationDayResponse.md)
 - [CompetitorBacklinkLookupSchema](docs/CompetitorBacklinkLookupSchema.md)
 - [CompetitorBacklinkLookupsResponse](docs/CompetitorBacklinkLookupsResponse.md)
 - [CompetitorBacklinkSummarySchema](docs/CompetitorBacklinkSummarySchema.md)
 - [CompetitorBacklinksResponse](docs/CompetitorBacklinksResponse.md)
 - [CompetitorGapPagesResponse](docs/CompetitorGapPagesResponse.md)
 - [CompetitorGapResponse](docs/CompetitorGapResponse.md)
 - [CompetitorGapRowSchema](docs/CompetitorGapRowSchema.md)
 - [CompetitorLinkSchema](docs/CompetitorLinkSchema.md)
 - [CompetitorMentionSchema](docs/CompetitorMentionSchema.md)
 - [CompetitorReferringSiteSchema](docs/CompetitorReferringSiteSchema.md)
 - [CompetitorStructureGapSchema](docs/CompetitorStructureGapSchema.md)
 - [CompetitorStructureHostSchema](docs/CompetitorStructureHostSchema.md)
 - [CompetitorVelocityHostSchema](docs/CompetitorVelocityHostSchema.md)
 - [CompetitorVelocitySectionSchema](docs/CompetitorVelocitySectionSchema.md)
 - [CompetitorVocabularyHostSchema](docs/CompetitorVocabularyHostSchema.md)
 - [CompetitorVocabularyTermHostSchema](docs/CompetitorVocabularyTermHostSchema.md)
 - [CompetitorVocabularyTermSchema](docs/CompetitorVocabularyTermSchema.md)
 - [CompleteOnboardingRequest](docs/CompleteOnboardingRequest.md)
 - [Completed](docs/Completed.md)
 - [ComponentAvailability](docs/ComponentAvailability.md)
 - [ComponentValidateRequest](docs/ComponentValidateRequest.md)
 - [ComponentValidationError](docs/ComponentValidationError.md)
 - [ComponentValidationResponse](docs/ComponentValidationResponse.md)
 - [ConfluencePageResponse](docs/ConfluencePageResponse.md)
 - [ConfluencePagesResponse](docs/ConfluencePagesResponse.md)
 - [ConfluenceSpaceResponse](docs/ConfluenceSpaceResponse.md)
 - [ConfluenceSpacesResponse](docs/ConfluenceSpacesResponse.md)
 - [ContactListAudienceRequest](docs/ContactListAudienceRequest.md)
 - [ContactListImportRequest](docs/ContactListImportRequest.md)
 - [ContactListImportResponse](docs/ContactListImportResponse.md)
 - [ContactListResponse](docs/ContactListResponse.md)
 - [ContentBriefOutlineSchema](docs/ContentBriefOutlineSchema.md)
 - [ContentBriefQuestionSchema](docs/ContentBriefQuestionSchema.md)
 - [ContentBriefSchema](docs/ContentBriefSchema.md)
 - [ContentBriefSectionSchema](docs/ContentBriefSectionSchema.md)
 - [ContentBriefSnippetSchema](docs/ContentBriefSnippetSchema.md)
 - [ContentBriefSnippetsSchema](docs/ContentBriefSnippetsSchema.md)
 - [ContentBriefSpecRowSchema](docs/ContentBriefSpecRowSchema.md)
 - [ContentBriefTermSchema](docs/ContentBriefTermSchema.md)
 - [ContentChangeSort](docs/ContentChangeSort.md)
 - [ContentChangeType](docs/ContentChangeType.md)
 - [ContentKeywordPagePairSort](docs/ContentKeywordPagePairSort.md)
 - [ContentScoreAiCitationSchema](docs/ContentScoreAiCitationSchema.md)
 - [ContentScoreCompetitorSchema](docs/ContentScoreCompetitorSchema.md)
 - [ContentScoreExportFormat](docs/ContentScoreExportFormat.md)
 - [ContentScoreFixSchema](docs/ContentScoreFixSchema.md)
 - [ContentScorePageSchema](docs/ContentScorePageSchema.md)
 - [ContentScoreRankingEvidenceSchema](docs/ContentScoreRankingEvidenceSchema.md)
 - [ContentScoreRankingProbabilitiesSchema](docs/ContentScoreRankingProbabilitiesSchema.md)
 - [ContentScoreRankingRangesSchema](docs/ContentScoreRankingRangesSchema.md)
 - [ContentScoreRequest](docs/ContentScoreRequest.md)
 - [ContentScoreResultSchema](docs/ContentScoreResultSchema.md)
 - [ContentScoreSchema](docs/ContentScoreSchema.md)
 - [ContentScoreSignalComparisonSchema](docs/ContentScoreSignalComparisonSchema.md)
 - [ContentScoreSignalRowSchema](docs/ContentScoreSignalRowSchema.md)
 - [ContentScoreSignalSourceSchema](docs/ContentScoreSignalSourceSchema.md)
 - [ContentScoreSignalsResponse](docs/ContentScoreSignalsResponse.md)
 - [ContentScoreTargetsSchema](docs/ContentScoreTargetsSchema.md)
 - [ContentScoresResponse](docs/ContentScoresResponse.md)
 - [ContentUpdatePayload](docs/ContentUpdatePayload.md)
 - [ContestedUrlSchema](docs/ContestedUrlSchema.md)
 - [CoreWebVitalsOverviewResponse](docs/CoreWebVitalsOverviewResponse.md)
 - [CostRecurrence](docs/CostRecurrence.md)
 - [CostSource](docs/CostSource.md)
 - [CountryHourItem](docs/CountryHourItem.md)
 - [CoverageRowSchema](docs/CoverageRowSchema.md)
 - [CoverageThresholdsResponse](docs/CoverageThresholdsResponse.md)
 - [CreatedAtFilter](docs/CreatedAtFilter.md)
 - [CredibleInterval](docs/CredibleInterval.md)
 - [CreditAlertSettingsRequest](docs/CreditAlertSettingsRequest.md)
 - [CreditBalanceResponse](docs/CreditBalanceResponse.md)
 - [CreditDailyChartDataRow](docs/CreditDailyChartDataRow.md)
 - [CreditDailyChartRequest](docs/CreditDailyChartRequest.md)
 - [CreditDailyChartResponse](docs/CreditDailyChartResponse.md)
 - [CreditDailyFlowChartDataRow](docs/CreditDailyFlowChartDataRow.md)
 - [CreditDailyFlowChartResponse](docs/CreditDailyFlowChartResponse.md)
 - [CreditDailyTransactionResponse](docs/CreditDailyTransactionResponse.md)
 - [CreditDailyTransactionSearchRequest](docs/CreditDailyTransactionSearchRequest.md)
 - [CreditSettingsResponse](docs/CreditSettingsResponse.md)
 - [CreditTransactionResponse](docs/CreditTransactionResponse.md)
 - [CreditTransactionSearchRequest](docs/CreditTransactionSearchRequest.md)
 - [CreditsFilter](docs/CreditsFilter.md)
 - [CruxDashboardSummaryResponse](docs/CruxDashboardSummaryResponse.md)
 - [CruxHistoryResponse](docs/CruxHistoryResponse.md)
 - [CruxHomepageMetrics](docs/CruxHomepageMetrics.md)
 - [CruxHomepageSummary](docs/CruxHomepageSummary.md)
 - [CruxImportStatusResponse](docs/CruxImportStatusResponse.md)
 - [CruxImportTriggerResponse](docs/CruxImportTriggerResponse.md)
 - [CruxPerformanceImpactResponse](docs/CruxPerformanceImpactResponse.md)
 - [CruxPromptRow](docs/CruxPromptRow.md)
 - [CruxUrlWebVitals](docs/CruxUrlWebVitals.md)
 - [CruxUrlWebVitalsResponse](docs/CruxUrlWebVitalsResponse.md)
 - [CtrCurveGrain](docs/CtrCurveGrain.md)
 - [CtrCurveLevel](docs/CtrCurveLevel.md)
 - [CtrGapAltitude](docs/CtrGapAltitude.md)
 - [CtrGapSort](docs/CtrGapSort.md)
 - [CurrencyCode](docs/CurrencyCode.md)
 - [CurrencyValueResponse](docs/CurrencyValueResponse.md)
 - [CustomCostType](docs/CustomCostType.md)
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
 - [DailyValueResponse](docs/DailyValueResponse.md)
 - [DashboardPageView](docs/DashboardPageView.md)
 - [DashboardUIEvent](docs/DashboardUIEvent.md)
 - [DashboardUsageRequest](docs/DashboardUsageRequest.md)
 - [DashboardUsageRequestEventsInner](docs/DashboardUsageRequestEventsInner.md)
 - [DashboardUsageResponse](docs/DashboardUsageResponse.md)
 - [Data](docs/Data.md)
 - [DaypartingDayOfMonthResponse](docs/DaypartingDayOfMonthResponse.md)
 - [DaypartingHourResponse](docs/DaypartingHourResponse.md)
 - [DaypartingResponse](docs/DaypartingResponse.md)
 - [DaypartingWeekdayHourResponse](docs/DaypartingWeekdayHourResponse.md)
 - [DecayAltitude](docs/DecayAltitude.md)
 - [DecayDirection](docs/DecayDirection.md)
 - [DecaySort](docs/DecaySort.md)
 - [DecayVerdict](docs/DecayVerdict.md)
 - [DecayWarning](docs/DecayWarning.md)
 - [DeleteNodeRequest](docs/DeleteNodeRequest.md)
 - [DeliveryDailyCountResponse](docs/DeliveryDailyCountResponse.md)
 - [DeliveryHistoryResponse](docs/DeliveryHistoryResponse.md)
 - [DeltaAbsolute](docs/DeltaAbsolute.md)
 - [DeltaPercent](docs/DeltaPercent.md)
 - [DemandCellItem](docs/DemandCellItem.md)
 - [DemandInsight](docs/DemandInsight.md)
 - [DemandKeywordSort](docs/DemandKeywordSort.md)
 - [DemandStatus](docs/DemandStatus.md)
 - [DesktopUsageEventRequest](docs/DesktopUsageEventRequest.md)
 - [DesktopUsageEventResponse](docs/DesktopUsageEventResponse.md)
 - [DetrendReference](docs/DetrendReference.md)
 - [DirectoryTreeSort](docs/DirectoryTreeSort.md)
 - [DistanceToCitationSchema](docs/DistanceToCitationSchema.md)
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
 - [DomainProfileSchema](docs/DomainProfileSchema.md)
 - [DomainRegistrationSchema](docs/DomainRegistrationSchema.md)
 - [DomainSemanticMapMeta](docs/DomainSemanticMapMeta.md)
 - [DomainSemanticMapResponse](docs/DomainSemanticMapResponse.md)
 - [DomainSemanticMapStatusResponse](docs/DomainSemanticMapStatusResponse.md)
 - [DomainSemanticPoint](docs/DomainSemanticPoint.md)
 - [DomainSemanticPointType](docs/DomainSemanticPointType.md)
 - [DriftyHeaderSchema](docs/DriftyHeaderSchema.md)
 - [DriverSuccessResponse](docs/DriverSuccessResponse.md)
 - [DriverType](docs/DriverType.md)
 - [DuplicateXDefaultSchema](docs/DuplicateXDefaultSchema.md)
 - [DurationFilter](docs/DurationFilter.md)
 - [EmailMode](docs/EmailMode.md)
 - [EmailPreviewResponse](docs/EmailPreviewResponse.md)
 - [EndDate](docs/EndDate.md)
 - [ErrorMessage](docs/ErrorMessage.md)
 - [EscalatedFilter](docs/EscalatedFilter.md)
 - [EshopPlatform](docs/EshopPlatform.md)
 - [EshopRevenueOverviewResponse](docs/EshopRevenueOverviewResponse.md)
 - [EventImpact](docs/EventImpact.md)
 - [EventWindow](docs/EventWindow.md)
 - [EventsInsight](docs/EventsInsight.md)
 - [ExcludeTags](docs/ExcludeTags.md)
 - [ExpectationId](docs/ExpectationId.md)
 - [ExpectationOperator](docs/ExpectationOperator.md)
 - [ExpectationTargetType](docs/ExpectationTargetType.md)
 - [FTType](docs/FTType.md)
 - [FailedFaqItem](docs/FailedFaqItem.md)
 - [FanOutQuerySchema](docs/FanOutQuerySchema.md)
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
 - [FinalVerdict](docs/FinalVerdict.md)
 - [FlagSeverity](docs/FlagSeverity.md)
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
 - [FlowBatchCsvExportRequest](docs/FlowBatchCsvExportRequest.md)
 - [FlowBatchExecuteRequest](docs/FlowBatchExecuteRequest.md)
 - [FlowBatchExportRequest](docs/FlowBatchExportRequest.md)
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
 - [FlowBatchStopAllResponse](docs/FlowBatchStopAllResponse.md)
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
 - [FlowCreditUsage](docs/FlowCreditUsage.md)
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
 - [FlowHuntAccountsAudienceRequest](docs/FlowHuntAccountsAudienceRequest.md)
 - [FlowHuntProductSlug](docs/FlowHuntProductSlug.md)
 - [FlowId](docs/FlowId.md)
 - [FlowInvokeRequest](docs/FlowInvokeRequest.md)
 - [FlowInvokeResponse](docs/FlowInvokeResponse.md)
 - [FlowInvokeStatus](docs/FlowInvokeStatus.md)
 - [FlowInvokeSyncRequest](docs/FlowInvokeSyncRequest.md)
 - [FlowMessageFeedbackRequest](docs/FlowMessageFeedbackRequest.md)
 - [FlowMessageFeedbackResponse](docs/FlowMessageFeedbackResponse.md)
 - [FlowName](docs/FlowName.md)
 - [FlowNode](docs/FlowNode.md)
 - [FlowNodeData](docs/FlowNodeData.md)
 - [FlowPromptChange](docs/FlowPromptChange.md)
 - [FlowResponse](docs/FlowResponse.md)
 - [FlowSearchRequest](docs/FlowSearchRequest.md)
 - [FlowSessionAgentCotMetadata](docs/FlowSessionAgentCotMetadata.md)
 - [FlowSessionAgentInitializedMetadata](docs/FlowSessionAgentInitializedMetadata.md)
 - [FlowSessionArtefactContentResponse](docs/FlowSessionArtefactContentResponse.md)
 - [FlowSessionArtefactInfo](docs/FlowSessionArtefactInfo.md)
 - [FlowSessionArtefactsMetadata](docs/FlowSessionArtefactsMetadata.md)
 - [FlowSessionAttachmentMetadata](docs/FlowSessionAttachmentMetadata.md)
 - [FlowSessionBackRequest](docs/FlowSessionBackRequest.md)
 - [FlowSessionConversationAnchorMetadata](docs/FlowSessionConversationAnchorMetadata.md)
 - [FlowSessionCreateFromFlowRequest](docs/FlowSessionCreateFromFlowRequest.md)
 - [FlowSessionCreateRequest](docs/FlowSessionCreateRequest.md)
 - [FlowSessionEvaluateClientJsMetadata](docs/FlowSessionEvaluateClientJsMetadata.md)
 - [FlowSessionEvent](docs/FlowSessionEvent.md)
 - [FlowSessionExportColumn](docs/FlowSessionExportColumn.md)
 - [FlowSessionFileAccessRequiredMetadata](docs/FlowSessionFileAccessRequiredMetadata.md)
 - [FlowSessionHITLApprovalMetadata](docs/FlowSessionHITLApprovalMetadata.md)
 - [FlowSessionHookRequest](docs/FlowSessionHookRequest.md)
 - [FlowSessionHookWaitingMetadata](docs/FlowSessionHookWaitingMetadata.md)
 - [FlowSessionIntegrationMissingMetadata](docs/FlowSessionIntegrationMissingMetadata.md)
 - [FlowSessionInvocationResponse](docs/FlowSessionInvocationResponse.md)
 - [FlowSessionInvokeRequest](docs/FlowSessionInvokeRequest.md)
 - [FlowSessionLoadingMetadata](docs/FlowSessionLoadingMetadata.md)
 - [FlowSessionMCPAuthRequiredMetadata](docs/FlowSessionMCPAuthRequiredMetadata.md)
 - [FlowSessionMessageFeedbackMetadata](docs/FlowSessionMessageFeedbackMetadata.md)
 - [FlowSessionMessageMetadata](docs/FlowSessionMessageMetadata.md)
 - [FlowSessionResponse](docs/FlowSessionResponse.md)
 - [FlowSessionResumeHookRequest](docs/FlowSessionResumeHookRequest.md)
 - [FlowSessionSearchRequest](docs/FlowSessionSearchRequest.md)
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
 - [FlowSessionViewExportRequest](docs/FlowSessionViewExportRequest.md)
 - [FlowSessionViewResponse](docs/FlowSessionViewResponse.md)
 - [FlowSessionViewSearchRequest](docs/FlowSessionViewSearchRequest.md)
 - [FlowSessionViewUpdateRequest](docs/FlowSessionViewUpdateRequest.md)
 - [FlowTargetSchema](docs/FlowTargetSchema.md)
 - [FlowType](docs/FlowType.md)
 - [FlowUpdate](docs/FlowUpdate.md)
 - [FlowValidateRequest](docs/FlowValidateRequest.md)
 - [FlowValidationError](docs/FlowValidationError.md)
 - [FlowValidationResponse](docs/FlowValidationResponse.md)
 - [FlowVersionHistoryResponse](docs/FlowVersionHistoryResponse.md)
 - [FlowVersionPromptChangesResponse](docs/FlowVersionPromptChangesResponse.md)
 - [FreshnessChangesResponse](docs/FreshnessChangesResponse.md)
 - [FreshnessCoverageReasonsSchema](docs/FreshnessCoverageReasonsSchema.md)
 - [FreshnessDaySchema](docs/FreshnessDaySchema.md)
 - [FreshnessDirectoriesResponse](docs/FreshnessDirectoriesResponse.md)
 - [FreshnessDirectorySchema](docs/FreshnessDirectorySchema.md)
 - [FreshnessHostDirectoriesSchema](docs/FreshnessHostDirectoriesSchema.md)
 - [FreshnessHostSchema](docs/FreshnessHostSchema.md)
 - [FreshnessHostsResponse](docs/FreshnessHostsResponse.md)
 - [FreshnessOrganicPositionImpactResponse](docs/FreshnessOrganicPositionImpactResponse.md)
 - [FreshnessOrganicPositionPointSchema](docs/FreshnessOrganicPositionPointSchema.md)
 - [FreshnessPositionImpactResponse](docs/FreshnessPositionImpactResponse.md)
 - [FreshnessPositionPointSchema](docs/FreshnessPositionPointSchema.md)
 - [FreshnessRecheckResponse](docs/FreshnessRecheckResponse.md)
 - [FreshnessSensitivityEvidenceResponse](docs/FreshnessSensitivityEvidenceResponse.md)
 - [FreshnessTimelineResponse](docs/FreshnessTimelineResponse.md)
 - [FreshnessUrlEventSchema](docs/FreshnessUrlEventSchema.md)
 - [GSCAdvancedPageResponse](docs/GSCAdvancedPageResponse.md)
 - [GSCAdvancedPointResponse](docs/GSCAdvancedPointResponse.md)
 - [GSCAdvancedReportResponse](docs/GSCAdvancedReportResponse.md)
 - [GSCBatchIndexingRequest](docs/GSCBatchIndexingRequest.md)
 - [GSCBatchIndexingResponse](docs/GSCBatchIndexingResponse.md)
 - [GSCCountryDeviceRowResponse](docs/GSCCountryDeviceRowResponse.md)
 - [GSCCountryInsightResponse](docs/GSCCountryInsightResponse.md)
 - [GSCCountryInsightsResponse](docs/GSCCountryInsightsResponse.md)
 - [GSCCountryOrdersResponse](docs/GSCCountryOrdersResponse.md)
 - [GSCDailyMetricsResponse](docs/GSCDailyMetricsResponse.md)
 - [GSCGroupedResponse](docs/GSCGroupedResponse.md)
 - [GSCGroupedRowResponse](docs/GSCGroupedRowResponse.md)
 - [GSCIndexCoverageItemResponse](docs/GSCIndexCoverageItemResponse.md)
 - [GSCIndexCoverageResponse](docs/GSCIndexCoverageResponse.md)
 - [GSCIndexingItem](docs/GSCIndexingItem.md)
 - [GSCIndexingRequest](docs/GSCIndexingRequest.md)
 - [GSCMetricChangesResponse](docs/GSCMetricChangesResponse.md)
 - [GSCMetricsResponse](docs/GSCMetricsResponse.md)
 - [GSCOverviewResponse](docs/GSCOverviewResponse.md)
 - [GSCSetAutoIndexingRequest](docs/GSCSetAutoIndexingRequest.md)
 - [GSCSitemapRequest](docs/GSCSitemapRequest.md)
 - [GSCSitemapsResponse](docs/GSCSitemapsResponse.md)
 - [GSCSurface](docs/GSCSurface.md)
 - [GSCURLInspectionRequest](docs/GSCURLInspectionRequest.md)
 - [GapCompetitorSchema](docs/GapCompetitorSchema.md)
 - [GapLinkSchema](docs/GapLinkSchema.md)
 - [GapPageSchema](docs/GapPageSchema.md)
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
 - [GoogleAllowedDirectoriesRequest](docs/GoogleAllowedDirectoriesRequest.md)
 - [GoogleAllowedDirectoriesResponse](docs/GoogleAllowedDirectoriesResponse.md)
 - [GoogleCalendarResponse](docs/GoogleCalendarResponse.md)
 - [GoogleCalendarsResponse](docs/GoogleCalendarsResponse.md)
 - [GoogleDriveFolderResponse](docs/GoogleDriveFolderResponse.md)
 - [GoogleDriveFoldersResponse](docs/GoogleDriveFoldersResponse.md)
 - [GooglePPCBreakdownPageResponse](docs/GooglePPCBreakdownPageResponse.md)
 - [GooglePPCBreakdownRowResponse](docs/GooglePPCBreakdownRowResponse.md)
 - [GooglePPCCampaignResponse](docs/GooglePPCCampaignResponse.md)
 - [GooglePPCCampaignsResponse](docs/GooglePPCCampaignsResponse.md)
 - [GooglePPCDailyMetricsResponse](docs/GooglePPCDailyMetricsResponse.md)
 - [GooglePPCGraphLinkResponse](docs/GooglePPCGraphLinkResponse.md)
 - [GooglePPCGraphNodeResponse](docs/GooglePPCGraphNodeResponse.md)
 - [GooglePPCKeywordGraphResponse](docs/GooglePPCKeywordGraphResponse.md)
 - [GooglePPCKeywordPageResponse](docs/GooglePPCKeywordPageResponse.md)
 - [GooglePPCKeywordResponse](docs/GooglePPCKeywordResponse.md)
 - [GooglePPCMetricsResponse](docs/GooglePPCMetricsResponse.md)
 - [GooglePPCOverviewResponse](docs/GooglePPCOverviewResponse.md)
 - [GooglePPCSearchTermPageResponse](docs/GooglePPCSearchTermPageResponse.md)
 - [GooglePPCSearchTermResponse](docs/GooglePPCSearchTermResponse.md)
 - [GooglePickerTokenResponse](docs/GooglePickerTokenResponse.md)
 - [GoogleSheetResponse](docs/GoogleSheetResponse.md)
 - [GoogleSheetsResponse](docs/GoogleSheetsResponse.md)
 - [GroupingPeriod](docs/GroupingPeriod.md)
 - [GscHourlyInsight](docs/GscHourlyInsight.md)
 - [HITLRespondRequest](docs/HITLRespondRequest.md)
 - [HTTPValidationError](docs/HTTPValidationError.md)
 - [HubSpotActorIdResponse](docs/HubSpotActorIdResponse.md)
 - [HubSpotActorsResponse](docs/HubSpotActorsResponse.md)
 - [HumanAgentSender](docs/HumanAgentSender.md)
 - [IdeaSort](docs/IdeaSort.md)
 - [ImageConvertRequest](docs/ImageConvertRequest.md)
 - [ImageInferenceRequest](docs/ImageInferenceRequest.md)
 - [ImageInferenceResponse](docs/ImageInferenceResponse.md)
 - [ImageInferenceResultResponse](docs/ImageInferenceResultResponse.md)
 - [ImageInferenceScheduleResponse](docs/ImageInferenceScheduleResponse.md)
 - [ImageInferenceScrollResponse](docs/ImageInferenceScrollResponse.md)
 - [ImageOptimizeRequest](docs/ImageOptimizeRequest.md)
 - [ImagePromptGenerationRequest](docs/ImagePromptGenerationRequest.md)
 - [ImagePromptResponse](docs/ImagePromptResponse.md)
 - [ImpactDailyPointSchema](docs/ImpactDailyPointSchema.md)
 - [ImpactDateWindowSchema](docs/ImpactDateWindowSchema.md)
 - [ImpactGeography](docs/ImpactGeography.md)
 - [ImpactMetricSchema](docs/ImpactMetricSchema.md)
 - [ImpactReason](docs/ImpactReason.md)
 - [ImpactStatus](docs/ImpactStatus.md)
 - [ImpactWindowKind](docs/ImpactWindowKind.md)
 - [ImportantEventCountriesResponse](docs/ImportantEventCountriesResponse.md)
 - [ImportantEventCountrySchema](docs/ImportantEventCountrySchema.md)
 - [ImportantEventImpactBatchResponse](docs/ImportantEventImpactBatchResponse.md)
 - [ImportantEventImpactMetricsResponse](docs/ImportantEventImpactMetricsResponse.md)
 - [ImportantEventImpactResponse](docs/ImportantEventImpactResponse.md)
 - [ImportantEventKind](docs/ImportantEventKind.md)
 - [ImportantEventSchema](docs/ImportantEventSchema.md)
 - [ImportantEventSource](docs/ImportantEventSource.md)
 - [ImportantEventsCoverageEntrySchema](docs/ImportantEventsCoverageEntrySchema.md)
 - [ImportantEventsCoverageStatus](docs/ImportantEventsCoverageStatus.md)
 - [ImportantEventsResponse](docs/ImportantEventsResponse.md)
 - [ImportedCategoryItem](docs/ImportedCategoryItem.md)
 - [ImprovePromptFromHistoryRequest](docs/ImprovePromptFromHistoryRequest.md)
 - [ImprovedPromptFromHistoryResponse](docs/ImprovedPromptFromHistoryResponse.md)
 - [InboxKind](docs/InboxKind.md)
 - [InboxStatus](docs/InboxStatus.md)
 - [InconclusiveReason](docs/InconclusiveReason.md)
 - [IndexBloatSort](docs/IndexBloatSort.md)
 - [IndexNowKeyFileResponse](docs/IndexNowKeyFileResponse.md)
 - [IndexNowScopedRequest](docs/IndexNowScopedRequest.md)
 - [IndexNowSetAutoSubmitRequest](docs/IndexNowSetAutoSubmitRequest.md)
 - [IndexNowSetKeyRequest](docs/IndexNowSetKeyRequest.md)
 - [IndexNowStatusResponse](docs/IndexNowStatusResponse.md)
 - [IndexNowSubmitRequest](docs/IndexNowSubmitRequest.md)
 - [IndexNowSubmitResponse](docs/IndexNowSubmitResponse.md)
 - [InferenceFileType](docs/InferenceFileType.md)
 - [InferenceFlowResponse](docs/InferenceFlowResponse.md)
 - [InferenceHistorySearchRequest](docs/InferenceHistorySearchRequest.md)
 - [InferenceHistorySearchRequestSearchAfterInner](docs/InferenceHistorySearchRequestSearchAfterInner.md)
 - [InferenceUserResponse](docs/InferenceUserResponse.md)
 - [InhouseAttachment](docs/InhouseAttachment.md)
 - [InitialIssueSeed](docs/InitialIssueSeed.md)
 - [InstagramDayResponse](docs/InstagramDayResponse.md)
 - [InstagramPeriodResponse](docs/InstagramPeriodResponse.md)
 - [InstagramProfileInformationResponse](docs/InstagramProfileInformationResponse.md)
 - [IntegrationCallbackCompleteRequest](docs/IntegrationCallbackCompleteRequest.md)
 - [IntegrationCategory](docs/IntegrationCategory.md)
 - [IntegrationDetailResponse](docs/IntegrationDetailResponse.md)
 - [IntegrationFlowResponse](docs/IntegrationFlowResponse.md)
 - [IntegrationGatewayResponse](docs/IntegrationGatewayResponse.md)
 - [IntegrationResponse](docs/IntegrationResponse.md)
 - [IntegrationSearchRequest](docs/IntegrationSearchRequest.md)
 - [IntegrationSlug](docs/IntegrationSlug.md)
 - [IntentHourItem](docs/IntentHourItem.md)
 - [IntentInsight](docs/IntentInsight.md)
 - [IntentTotal](docs/IntentTotal.md)
 - [InverseGapSort](docs/InverseGapSort.md)
 - [InvisibleWinnerSort](docs/InvisibleWinnerSort.md)
 - [IpaddressFilter](docs/IpaddressFilter.md)
 - [Issue](docs/Issue.md)
 - [Issue1](docs/Issue1.md)
 - [IssueEffort](docs/IssueEffort.md)
 - [IssueKind](docs/IssueKind.md)
 - [IssuePriority](docs/IssuePriority.md)
 - [IssueResolution](docs/IssueResolution.md)
 - [IssueScanAgent](docs/IssueScanAgent.md)
 - [IssueScanAgentAccess](docs/IssueScanAgentAccess.md)
 - [IssueScanBot](docs/IssueScanBot.md)
 - [IssueScanCheck](docs/IssueScanCheck.md)
 - [IssueScanCrux](docs/IssueScanCrux.md)
 - [IssueScanDiscover](docs/IssueScanDiscover.md)
 - [IssueScanGoogle](docs/IssueScanGoogle.md)
 - [IssueScanGoogleResult](docs/IssueScanGoogleResult.md)
 - [IssueScanLabPage](docs/IssueScanLabPage.md)
 - [IssueScanOrganicResult](docs/IssueScanOrganicResult.md)
 - [IssueScanPage](docs/IssueScanPage.md)
 - [IssueScanPages](docs/IssueScanPages.md)
 - [IssueScanPrompt](docs/IssueScanPrompt.md)
 - [IssueScanScore](docs/IssueScanScore.md)
 - [IssueScanScoreParts](docs/IssueScanScoreParts.md)
 - [IssueScanSpeed](docs/IssueScanSpeed.md)
 - [IssueStatus](docs/IssueStatus.md)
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
 - [KeywordIdeaRow](docs/KeywordIdeaRow.md)
 - [KeywordIdeasPage](docs/KeywordIdeasPage.md)
 - [KeywordIdeasRequest](docs/KeywordIdeasRequest.md)
 - [KeywordListAddRequest](docs/KeywordListAddRequest.md)
 - [KeywordListCreateRequest](docs/KeywordListCreateRequest.md)
 - [KeywordListDetailResponse](docs/KeywordListDetailResponse.md)
 - [KeywordListRemoveRequest](docs/KeywordListRemoveRequest.md)
 - [KeywordListSummaryResponse](docs/KeywordListSummaryResponse.md)
 - [KeywordListUpdateRequest](docs/KeywordListUpdateRequest.md)
 - [KeywordListsResponse](docs/KeywordListsResponse.md)
 - [KeywordMonthlySearch](docs/KeywordMonthlySearch.md)
 - [KeywordPagePairSort](docs/KeywordPagePairSort.md)
 - [KeywordResearchHistoryResponse](docs/KeywordResearchHistoryResponse.md)
 - [KeywordResearchResultResponse](docs/KeywordResearchResultResponse.md)
 - [KeywordResearchRow](docs/KeywordResearchRow.md)
 - [KeywordResearchSearchRequest](docs/KeywordResearchSearchRequest.md)
 - [KeywordResearchSearchSummaryResponse](docs/KeywordResearchSearchSummaryResponse.md)
 - [KeywordResearchSource](docs/KeywordResearchSource.md)
 - [KeywordRevenueInsight](docs/KeywordRevenueInsight.md)
 - [KeywordRevenueItem](docs/KeywordRevenueItem.md)
 - [KeywordSeedSuggestions](docs/KeywordSeedSuggestions.md)
 - [KeywordSeedSuggestionsRequest](docs/KeywordSeedSuggestionsRequest.md)
 - [LagBucketItem](docs/LagBucketItem.md)
 - [LangfuseRequest](docs/LangfuseRequest.md)
 - [LastMessageAtFilter](docs/LastMessageAtFilter.md)
 - [LighthouseAudit](docs/LighthouseAudit.md)
 - [LighthouseAuditEvidenceInnerValue](docs/LighthouseAuditEvidenceInnerValue.md)
 - [LighthouseCategoryScores](docs/LighthouseCategoryScores.md)
 - [LighthouseFieldData](docs/LighthouseFieldData.md)
 - [LighthouseMetrics](docs/LighthouseMetrics.md)
 - [LighthousePageMeasurement](docs/LighthousePageMeasurement.md)
 - [LighthousePageReport](docs/LighthousePageReport.md)
 - [LighthouseReportHistoryResponse](docs/LighthouseReportHistoryResponse.md)
 - [LighthouseReportRequest](docs/LighthouseReportRequest.md)
 - [LighthouseReportResponse](docs/LighthouseReportResponse.md)
 - [LighthouseReportSummaryResponse](docs/LighthouseReportSummaryResponse.md)
 - [LighthouseResourceType](docs/LighthouseResourceType.md)
 - [LighthouseResources](docs/LighthouseResources.md)
 - [Limit](docs/Limit.md)
 - [LinkAiCitationsSchema](docs/LinkAiCitationsSchema.md)
 - [LinkBuildingSettingsResponse](docs/LinkBuildingSettingsResponse.md)
 - [LinkBuildingSettingsUpdateRequest](docs/LinkBuildingSettingsUpdateRequest.md)
 - [LinkClusterSchema](docs/LinkClusterSchema.md)
 - [LinkContentMatchSchema](docs/LinkContentMatchSchema.md)
 - [LinkDemandEvidence](docs/LinkDemandEvidence.md)
 - [LinkDemandPlannerProvenance](docs/LinkDemandPlannerProvenance.md)
 - [LinkDomainPriceInput](docs/LinkDomainPriceInput.md)
 - [LinkImpactLinkSchema](docs/LinkImpactLinkSchema.md)
 - [LinkImpactPointSchema](docs/LinkImpactPointSchema.md)
 - [LinkKeywordMatch](docs/LinkKeywordMatch.md)
 - [LinkLocalesResponse](docs/LinkLocalesResponse.md)
 - [LinkOfferAnalysisResponse](docs/LinkOfferAnalysisResponse.md)
 - [LinkOfferEvaluationResponse](docs/LinkOfferEvaluationResponse.md)
 - [LinkOfferRequest](docs/LinkOfferRequest.md)
 - [LinkPageLabelsSchema](docs/LinkPageLabelsSchema.md)
 - [LinkPageRefreshRequest](docs/LinkPageRefreshRequest.md)
 - [LinkPageRefreshResponse](docs/LinkPageRefreshResponse.md)
 - [LinkPartnerCreateRequest](docs/LinkPartnerCreateRequest.md)
 - [LinkPartnerCurrenciesResponse](docs/LinkPartnerCurrenciesResponse.md)
 - [LinkPartnerDomainsAppendRequest](docs/LinkPartnerDomainsAppendRequest.md)
 - [LinkPartnerEconomicsSchema](docs/LinkPartnerEconomicsSchema.md)
 - [LinkPartnerListResponse](docs/LinkPartnerListResponse.md)
 - [LinkPartnerOfferedDomainSchema](docs/LinkPartnerOfferedDomainSchema.md)
 - [LinkPartnerSchema](docs/LinkPartnerSchema.md)
 - [LinkPartnerSpendSchema](docs/LinkPartnerSpendSchema.md)
 - [LinkPartnerStage](docs/LinkPartnerStage.md)
 - [LinkPartnerUpdateRequest](docs/LinkPartnerUpdateRequest.md)
 - [LinkPartnerUpdateRequestDomainPricesValue](docs/LinkPartnerUpdateRequestDomainPricesValue.md)
 - [LinkPlacementListResponse](docs/LinkPlacementListResponse.md)
 - [LinkPlacementSchema](docs/LinkPlacementSchema.md)
 - [LinkPlacementSort](docs/LinkPlacementSort.md)
 - [LinkPolicySchema](docs/LinkPolicySchema.md)
 - [LinkPreviewMatchSchema](docs/LinkPreviewMatchSchema.md)
 - [LinkPreviewResponse](docs/LinkPreviewResponse.md)
 - [LinkProspectAddRequest](docs/LinkProspectAddRequest.md)
 - [LinkProspectAddResponse](docs/LinkProspectAddResponse.md)
 - [LinkPublicProfileCreateRequest](docs/LinkPublicProfileCreateRequest.md)
 - [LinkPublicProfileResponse](docs/LinkPublicProfileResponse.md)
 - [LinkRelevance](docs/LinkRelevance.md)
 - [LinkResourceType](docs/LinkResourceType.md)
 - [LinkRiskReasonSchema](docs/LinkRiskReasonSchema.md)
 - [LinkRiskSchema](docs/LinkRiskSchema.md)
 - [LinkRuleBulkFilter](docs/LinkRuleBulkFilter.md)
 - [LinkRuleBulkIdsRequest](docs/LinkRuleBulkIdsRequest.md)
 - [LinkRuleBulkLocaleRequest](docs/LinkRuleBulkLocaleRequest.md)
 - [LinkRuleBulkPriorityRequest](docs/LinkRuleBulkPriorityRequest.md)
 - [LinkRuleBulkResultResponse](docs/LinkRuleBulkResultResponse.md)
 - [LinkRuleBulkStatusRequest](docs/LinkRuleBulkStatusRequest.md)
 - [LinkRuleCapacityResponse](docs/LinkRuleCapacityResponse.md)
 - [LinkRuleCreateRequest](docs/LinkRuleCreateRequest.md)
 - [LinkRuleImportStartResponse](docs/LinkRuleImportStartResponse.md)
 - [LinkRuleListResponse](docs/LinkRuleListResponse.md)
 - [LinkRuleSchema](docs/LinkRuleSchema.md)
 - [LinkRuleSort](docs/LinkRuleSort.md)
 - [LinkRuleSortOrder](docs/LinkRuleSortOrder.md)
 - [LinkRuleStatus](docs/LinkRuleStatus.md)
 - [LinkRuleUpdateRequest](docs/LinkRuleUpdateRequest.md)
 - [LinkRunListResponse](docs/LinkRunListResponse.md)
 - [LinkRunSchema](docs/LinkRunSchema.md)
 - [LinkRunSort](docs/LinkRunSort.md)
 - [LinkSiteSummarySchema](docs/LinkSiteSummarySchema.md)
 - [LinkSuggestionBulkEnabledRequest](docs/LinkSuggestionBulkEnabledRequest.md)
 - [LinkSuggestionBulkFilter](docs/LinkSuggestionBulkFilter.md)
 - [LinkSuggestionBulkResultResponse](docs/LinkSuggestionBulkResultResponse.md)
 - [LinkSuggestionListResponse](docs/LinkSuggestionListResponse.md)
 - [LinkSuggestionSort](docs/LinkSuggestionSort.md)
 - [LinkTargetAnchorMixResponse](docs/LinkTargetAnchorMixResponse.md)
 - [LinkTargetCandidateSchema](docs/LinkTargetCandidateSchema.md)
 - [LinkTargetCandidatesResponse](docs/LinkTargetCandidatesResponse.md)
 - [LinkTargetCreateRequest](docs/LinkTargetCreateRequest.md)
 - [LinkTargetImpactResponse](docs/LinkTargetImpactResponse.md)
 - [LinkTargetListResponse](docs/LinkTargetListResponse.md)
 - [LinkTargetPriority](docs/LinkTargetPriority.md)
 - [LinkTargetSchema](docs/LinkTargetSchema.md)
 - [LinkTargetUpdateRequest](docs/LinkTargetUpdateRequest.md)
 - [LinkedInAudienceResponse](docs/LinkedInAudienceResponse.md)
 - [LinkedInAudienceRowResponse](docs/LinkedInAudienceRowResponse.md)
 - [LinkedInAudienceTotalsResponse](docs/LinkedInAudienceTotalsResponse.md)
 - [LinkedInBudgetCampaignResponse](docs/LinkedInBudgetCampaignResponse.md)
 - [LinkedInBudgetGroupResponse](docs/LinkedInBudgetGroupResponse.md)
 - [LinkedInBudgetsResponse](docs/LinkedInBudgetsResponse.md)
 - [LinkedInCampaignGroupRowResponse](docs/LinkedInCampaignGroupRowResponse.md)
 - [LinkedInCampaignGroupsResponse](docs/LinkedInCampaignGroupsResponse.md)
 - [LinkedInCampaignRowResponse](docs/LinkedInCampaignRowResponse.md)
 - [LinkedInCampaignsResponse](docs/LinkedInCampaignsResponse.md)
 - [LinkedInCompaniesResponse](docs/LinkedInCompaniesResponse.md)
 - [LinkedInCompanyRowResponse](docs/LinkedInCompanyRowResponse.md)
 - [LinkedInCompanyTotalsResponse](docs/LinkedInCompanyTotalsResponse.md)
 - [LinkedInConversionsDayResponse](docs/LinkedInConversionsDayResponse.md)
 - [LinkedInConversionsGroupResponse](docs/LinkedInConversionsGroupResponse.md)
 - [LinkedInConversionsMetricsResponse](docs/LinkedInConversionsMetricsResponse.md)
 - [LinkedInConversionsResponse](docs/LinkedInConversionsResponse.md)
 - [LinkedInCostTrendMonthResponse](docs/LinkedInCostTrendMonthResponse.md)
 - [LinkedInCostTrendsResponse](docs/LinkedInCostTrendsResponse.md)
 - [LinkedInCreativeRowResponse](docs/LinkedInCreativeRowResponse.md)
 - [LinkedInCreativesResponse](docs/LinkedInCreativesResponse.md)
 - [LinkedInFilterOptionResponse](docs/LinkedInFilterOptionResponse.md)
 - [LinkedInFilterOptionsResponse](docs/LinkedInFilterOptionsResponse.md)
 - [LinkedInFrequencyAccountResponse](docs/LinkedInFrequencyAccountResponse.md)
 - [LinkedInFrequencyGroupResponse](docs/LinkedInFrequencyGroupResponse.md)
 - [LinkedInFrequencyPointResponse](docs/LinkedInFrequencyPointResponse.md)
 - [LinkedInFrequencyResponse](docs/LinkedInFrequencyResponse.md)
 - [LinkedInFrequencyThresholdsResponse](docs/LinkedInFrequencyThresholdsResponse.md)
 - [LinkedInMetricChangeResponse](docs/LinkedInMetricChangeResponse.md)
 - [LinkedInMoversMetricsResponse](docs/LinkedInMoversMetricsResponse.md)
 - [LinkedInMoversResponse](docs/LinkedInMoversResponse.md)
 - [LinkedInMoversRowResponse](docs/LinkedInMoversRowResponse.md)
 - [LinkedInPacingMonthResponse](docs/LinkedInPacingMonthResponse.md)
 - [LinkedInPacingResponse](docs/LinkedInPacingResponse.md)
 - [LinkedInPerformanceDayResponse](docs/LinkedInPerformanceDayResponse.md)
 - [LinkedInPerformanceResponse](docs/LinkedInPerformanceResponse.md)
 - [LinkedInReportWindowResponse](docs/LinkedInReportWindowResponse.md)
 - [LinkedInRestatementDayResponse](docs/LinkedInRestatementDayResponse.md)
 - [LinkedInRestatementMaturityResponse](docs/LinkedInRestatementMaturityResponse.md)
 - [LinkedInRestatementResponse](docs/LinkedInRestatementResponse.md)
 - [LinkedInWeekdayResponse](docs/LinkedInWeekdayResponse.md)
 - [LinkedInWeekdayRowResponse](docs/LinkedInWeekdayRowResponse.md)
 - [LinkedInWeekdayTotalsResponse](docs/LinkedInWeekdayTotalsResponse.md)
 - [LlmsCheckResultSchema](docs/LlmsCheckResultSchema.md)
 - [LlmsReviewComparisonResponse](docs/LlmsReviewComparisonResponse.md)
 - [LlmsReviewComparisonRow](docs/LlmsReviewComparisonRow.md)
 - [LlmsReviewReportResponse](docs/LlmsReviewReportResponse.md)
 - [LlmsReviewReprocessResponse](docs/LlmsReviewReprocessResponse.md)
 - [LlmsTxtActivitySchema](docs/LlmsTxtActivitySchema.md)
 - [LocalResultBrandMention](docs/LocalResultBrandMention.md)
 - [LocalResultCollector](docs/LocalResultCollector.md)
 - [LocalResultCompetitorMention](docs/LocalResultCompetitorMention.md)
 - [LocalResultDomainMention](docs/LocalResultDomainMention.md)
 - [LocalResultEngine](docs/LocalResultEngine.md)
 - [LocalResultItem](docs/LocalResultItem.md)
 - [LocalResultSource](docs/LocalResultSource.md)
 - [LocalResultStatus](docs/LocalResultStatus.md)
 - [LogEntryLevel](docs/LogEntryLevel.md)
 - [LogEntryType](docs/LogEntryType.md)
 - [LogResponse](docs/LogResponse.md)
 - [LogsSearchRequest](docs/LogsSearchRequest.md)
 - [LosingPageOverviewResponse](docs/LosingPageOverviewResponse.md)
 - [LosingPagesOverviewResponse](docs/LosingPagesOverviewResponse.md)
 - [LostLinkSchema](docs/LostLinkSchema.md)
 - [LostLinksResponse](docs/LostLinksResponse.md)
 - [MCPCapabilityBinding](docs/MCPCapabilityBinding.md)
 - [MCPConnectorAuthPayload](docs/MCPConnectorAuthPayload.md)
 - [MCPConnectorCreateRequest](docs/MCPConnectorCreateRequest.md)
 - [MCPConnectorOAuthAuthorizationUrlResponse](docs/MCPConnectorOAuthAuthorizationUrlResponse.md)
 - [MCPConnectorOAuthStartResponse](docs/MCPConnectorOAuthStartResponse.md)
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
 - [MarketGrain](docs/MarketGrain.md)
 - [MarketRollupResponse](docs/MarketRollupResponse.md)
 - [MarketRollupRowSchema](docs/MarketRollupRowSchema.md)
 - [MarketingAccessResponse](docs/MarketingAccessResponse.md)
 - [MarketingAudienceRequest](docs/MarketingAudienceRequest.md)
 - [MarketingChannelKind](docs/MarketingChannelKind.md)
 - [MarketingConsentRequest](docs/MarketingConsentRequest.md)
 - [MarketingConsentResponse](docs/MarketingConsentResponse.md)
 - [MarketingTestSendRequest](docs/MarketingTestSendRequest.md)
 - [MarketingVariableResponse](docs/MarketingVariableResponse.md)
 - [MartTable](docs/MartTable.md)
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
 - [MetaCampaignRowResponse](docs/MetaCampaignRowResponse.md)
 - [MetaCampaignsResponse](docs/MetaCampaignsResponse.md)
 - [MetaFilterOptionResponse](docs/MetaFilterOptionResponse.md)
 - [MetaFilterOptionsResponse](docs/MetaFilterOptionsResponse.md)
 - [MetaPerformanceDayResponse](docs/MetaPerformanceDayResponse.md)
 - [MetaPerformanceResponse](docs/MetaPerformanceResponse.md)
 - [MetaScalingAccountActionResponse](docs/MetaScalingAccountActionResponse.md)
 - [MetaScalingCacCeilingsResponse](docs/MetaScalingCacCeilingsResponse.md)
 - [MetaScalingCurrentSpendResponse](docs/MetaScalingCurrentSpendResponse.md)
 - [MetaScalingCustomerValueResponse](docs/MetaScalingCustomerValueResponse.md)
 - [MetaScalingLtvPointResponse](docs/MetaScalingLtvPointResponse.md)
 - [MetaScalingMarginalCacResponse](docs/MetaScalingMarginalCacResponse.md)
 - [MetaScalingPayloadResponse](docs/MetaScalingPayloadResponse.md)
 - [MetaScalingProfitDeltaResponse](docs/MetaScalingProfitDeltaResponse.md)
 - [MetaScalingSpendCorridorResponse](docs/MetaScalingSpendCorridorResponse.md)
 - [MetaScalingSpendTierResponse](docs/MetaScalingSpendTierResponse.md)
 - [MetaScalingStepResponse](docs/MetaScalingStepResponse.md)
 - [MetaScalingSummaryResponse](docs/MetaScalingSummaryResponse.md)
 - [Metadata](docs/Metadata.md)
 - [MetricAvailability](docs/MetricAvailability.md)
 - [MetricChannelInput](docs/MetricChannelInput.md)
 - [MetricImpactSchema](docs/MetricImpactSchema.md)
 - [MissingAngleSchema](docs/MissingAngleSchema.md)
 - [MissingCostMarginPct](docs/MissingCostMarginPct.md)
 - [MissingSelfReferenceSchema](docs/MissingSelfReferenceSchema.md)
 - [MmmCampaignGroupSuggestionRequest](docs/MmmCampaignGroupSuggestionRequest.md)
 - [MmmCampaignGroupSuggestionResponse](docs/MmmCampaignGroupSuggestionResponse.md)
 - [MmmCampaignListResponse](docs/MmmCampaignListResponse.md)
 - [MmmCampaignNameRule](docs/MmmCampaignNameRule.md)
 - [MmmCampaignResponse](docs/MmmCampaignResponse.md)
 - [MmmChannelMapping](docs/MmmChannelMapping.md)
 - [MmmChannelSource](docs/MmmChannelSource.md)
 - [MmmConversionGoal](docs/MmmConversionGoal.md)
 - [MmmConversionSourceResponse](docs/MmmConversionSourceResponse.md)
 - [MmmCustomCostSourceResponse](docs/MmmCustomCostSourceResponse.md)
 - [MmmDiagnostics](docs/MmmDiagnostics.md)
 - [MmmGa4EventListResponse](docs/MmmGa4EventListResponse.md)
 - [MmmGa4EventResponse](docs/MmmGa4EventResponse.md)
 - [MmmJobListResponse](docs/MmmJobListResponse.md)
 - [MmmJobProgress](docs/MmmJobProgress.md)
 - [MmmJobResponse](docs/MmmJobResponse.md)
 - [MmmJobStartRequest](docs/MmmJobStartRequest.md)
 - [MmmMarketingChannelSourceResponse](docs/MmmMarketingChannelSourceResponse.md)
 - [MmmModelCreateRequest](docs/MmmModelCreateRequest.md)
 - [MmmModelListResponse](docs/MmmModelListResponse.md)
 - [MmmModelResponse](docs/MmmModelResponse.md)
 - [MmmModelResult](docs/MmmModelResult.md)
 - [MmmModelSummaryResponse](docs/MmmModelSummaryResponse.md)
 - [MmmModelUpdateRequest](docs/MmmModelUpdateRequest.md)
 - [MmmModelVersionListResponse](docs/MmmModelVersionListResponse.md)
 - [MmmModelVersionResponse](docs/MmmModelVersionResponse.md)
 - [MmmOrganicChannelKeyResponse](docs/MmmOrganicChannelKeyResponse.md)
 - [MmmOutcome](docs/MmmOutcome.md)
 - [MmmPriorMetadata](docs/MmmPriorMetadata.md)
 - [MmmPriorSensitivity](docs/MmmPriorSensitivity.md)
 - [MmmPriorSensitivityRun](docs/MmmPriorSensitivityRun.md)
 - [MmmPurpose](docs/MmmPurpose.md)
 - [MmmReadinessIssueResponse](docs/MmmReadinessIssueResponse.md)
 - [MmmReadinessResponse](docs/MmmReadinessResponse.md)
 - [MmmScenarioListResponse](docs/MmmScenarioListResponse.md)
 - [MmmScenarioResponse](docs/MmmScenarioResponse.md)
 - [MmmScenarioResult](docs/MmmScenarioResult.md)
 - [MmmScenarioStartRequest](docs/MmmScenarioStartRequest.md)
 - [MmmSourceChannelResponse](docs/MmmSourceChannelResponse.md)
 - [MmmSourceConnectionResponse](docs/MmmSourceConnectionResponse.md)
 - [MmmSourceMetadataResponse](docs/MmmSourceMetadataResponse.md)
 - [MmmSourceOutcomeResponse](docs/MmmSourceOutcomeResponse.md)
 - [MmmSuggestedCampaignGroupResponse](docs/MmmSuggestedCampaignGroupResponse.md)
 - [MmmTimePoint](docs/MmmTimePoint.md)
 - [MmmTrainingPhase](docs/MmmTrainingPhase.md)
 - [MmmWorkspaceStatusResponse](docs/MmmWorkspaceStatusResponse.md)
 - [ModelCapabilitiesResponse](docs/ModelCapabilitiesResponse.md)
 - [ModelCategoryResponse](docs/ModelCategoryResponse.md)
 - [ModelLimitsResponse](docs/ModelLimitsResponse.md)
 - [ModelResponse](docs/ModelResponse.md)
 - [MoveReason](docs/MoveReason.md)
 - [MoverCauseKind](docs/MoverCauseKind.md)
 - [MoverCauseWarning](docs/MoverCauseWarning.md)
 - [MoverContextKind](docs/MoverContextKind.md)
 - [MsgCountFilter](docs/MsgCountFilter.md)
 - [NGramChannel](docs/NGramChannel.md)
 - [NearestRivalSchema](docs/NearestRivalSchema.md)
 - [NegativeFeedback](docs/NegativeFeedback.md)
 - [NetDeltaPercent](docs/NetDeltaPercent.md)
 - [NetworkDomainSchema](docs/NetworkDomainSchema.md)
 - [NetworkLinkSchema](docs/NetworkLinkSchema.md)
 - [NewCustomerAcquisitionResponse](docs/NewCustomerAcquisitionResponse.md)
 - [NewCustomerCacDayResponse](docs/NewCustomerCacDayResponse.md)
 - [NewCustomerCacResponse](docs/NewCustomerCacResponse.md)
 - [NewPageCandidateResponse](docs/NewPageCandidateResponse.md)
 - [NewPageItem](docs/NewPageItem.md)
 - [NewPagesInsight](docs/NewPagesInsight.md)
 - [NodeDetailRequest](docs/NodeDetailRequest.md)
 - [NodeUpdateRequest](docs/NodeUpdateRequest.md)
 - [NonCanonicalWithImpressionsSchema](docs/NonCanonicalWithImpressionsSchema.md)
 - [NonReciprocalAlternateSchema](docs/NonReciprocalAlternateSchema.md)
 - [NotificationDeliveriesResponse](docs/NotificationDeliveriesResponse.md)
 - [NotificationDeliveryHtmlResponse](docs/NotificationDeliveryHtmlResponse.md)
 - [NotificationDeliveryItemSchema](docs/NotificationDeliveryItemSchema.md)
 - [NotificationDeliveryStatus](docs/NotificationDeliveryStatus.md)
 - [NotificationSettingsManager](docs/NotificationSettingsManager.md)
 - [NotificationSettingsResponse](docs/NotificationSettingsResponse.md)
 - [NotificationSettingsUpdateRequest](docs/NotificationSettingsUpdateRequest.md)
 - [ObservabilityDriverResponse](docs/ObservabilityDriverResponse.md)
 - [ObservedValue](docs/ObservedValue.md)
 - [OllamaListModelsRequest](docs/OllamaListModelsRequest.md)
 - [OllamaListModelsResponse](docs/OllamaListModelsResponse.md)
 - [OnboardingPrimaryGoal](docs/OnboardingPrimaryGoal.md)
 - [OnboardingProfileRequest](docs/OnboardingProfileRequest.md)
 - [OnboardingStateResponse](docs/OnboardingStateResponse.md)
 - [OpportunityDateRange](docs/OpportunityDateRange.md)
 - [OpportunityTypeSummary](docs/OpportunityTypeSummary.md)
 - [OptOutImportResponse](docs/OptOutImportResponse.md)
 - [OptimizedPromptResponse](docs/OptimizedPromptResponse.md)
 - [OrderState](docs/OrderState.md)
 - [OrganicOverviewResponse](docs/OrganicOverviewResponse.md)
 - [OrganicReportFreshnessResponse](docs/OrganicReportFreshnessResponse.md)
 - [OrganicSearchGroup](docs/OrganicSearchGroup.md)
 - [OrganicSearchSort](docs/OrganicSearchSort.md)
 - [OverviewDestinationResponse](docs/OverviewDestinationResponse.md)
 - [OverviewFlagResponse](docs/OverviewFlagResponse.md)
 - [PageFamilyDateRangeSchema](docs/PageFamilyDateRangeSchema.md)
 - [PageFamilyHealthResponse](docs/PageFamilyHealthResponse.md)
 - [PageFamilyLanguageTotalSchema](docs/PageFamilyLanguageTotalSchema.md)
 - [PageFamilyTrafficMemberSchema](docs/PageFamilyTrafficMemberSchema.md)
 - [PageFamilyTrafficResponse](docs/PageFamilyTrafficResponse.md)
 - [PageFamilyTrafficSchema](docs/PageFamilyTrafficSchema.md)
 - [PageFitSchema](docs/PageFitSchema.md)
 - [PageQueryMode](docs/PageQueryMode.md)
 - [PageTrafficTotalsSchema](docs/PageTrafficTotalsSchema.md)
 - [Pagination](docs/Pagination.md)
 - [PaidBreakdownSort](docs/PaidBreakdownSort.md)
 - [PaidGapsSort](docs/PaidGapsSort.md)
 - [PaidHourItem](docs/PaidHourItem.md)
 - [PaidInsight](docs/PaidInsight.md)
 - [PaidKeywordPagePairSort](docs/PaidKeywordPagePairSort.md)
 - [PaidKeywordSort](docs/PaidKeywordSort.md)
 - [PaidPoint](docs/PaidPoint.md)
 - [PaidSearchTermSort](docs/PaidSearchTermSort.md)
 - [ParetoBasis](docs/ParetoBasis.md)
 - [PartnerNetworkLinkSchema](docs/PartnerNetworkLinkSchema.md)
 - [PartnerNetworkResponse](docs/PartnerNetworkResponse.md)
 - [PartnerRefSchema](docs/PartnerRefSchema.md)
 - [PausedReason](docs/PausedReason.md)
 - [PaymentFeePct](docs/PaymentFeePct.md)
 - [PaymentMethodKind](docs/PaymentMethodKind.md)
 - [PerDayFeedback](docs/PerDayFeedback.md)
 - [PerDaySessionDurationResponse](docs/PerDaySessionDurationResponse.md)
 - [PhotoAIEffectResponse](docs/PhotoAIEffectResponse.md)
 - [PhotoAIStyleResponse](docs/PhotoAIStyleResponse.md)
 - [PhotoAITemplateResponse](docs/PhotoAITemplateResponse.md)
 - [PlannerConnectionState](docs/PlannerConnectionState.md)
 - [PlannerKeywordMetrics](docs/PlannerKeywordMetrics.md)
 - [PlannerMonth](docs/PlannerMonth.md)
 - [PlannerNetwork](docs/PlannerNetwork.md)
 - [PlannerProvenance](docs/PlannerProvenance.md)
 - [PlannerStatus](docs/PlannerStatus.md)
 - [PlannerTargetingEcho](docs/PlannerTargetingEcho.md)
 - [PlannerUsage](docs/PlannerUsage.md)
 - [PointerType](docs/PointerType.md)
 - [PollImprovedPromptRequest](docs/PollImprovedPromptRequest.md)
 - [PositionMoverCauseResponse](docs/PositionMoverCauseResponse.md)
 - [PositionMoverCausesResponse](docs/PositionMoverCausesResponse.md)
 - [PositionMoverCausesRowResponse](docs/PositionMoverCausesRowResponse.md)
 - [PositionMoverContextEventResponse](docs/PositionMoverContextEventResponse.md)
 - [PositionMoverCrossingCellResponse](docs/PositionMoverCrossingCellResponse.md)
 - [PositionMoverCrossingResponse](docs/PositionMoverCrossingResponse.md)
 - [PositionMoverDailyCountsResponse](docs/PositionMoverDailyCountsResponse.md)
 - [PositionMoverDailyMovementResponse](docs/PositionMoverDailyMovementResponse.md)
 - [PositionMoverGrain](docs/PositionMoverGrain.md)
 - [PositionMoverGroup](docs/PositionMoverGroup.md)
 - [PositionMoverPointResponse](docs/PositionMoverPointResponse.md)
 - [PositionMoverSegmentAxis](docs/PositionMoverSegmentAxis.md)
 - [PositionMoverSegmentMetricsResponse](docs/PositionMoverSegmentMetricsResponse.md)
 - [PositionMoverSegmentsResponse](docs/PositionMoverSegmentsResponse.md)
 - [PositionMoversCountsResponse](docs/PositionMoversCountsResponse.md)
 - [PositionMoversDateRangeResponse](docs/PositionMoversDateRangeResponse.md)
 - [PositionMoversResponse](docs/PositionMoversResponse.md)
 - [PositiveFeedback](docs/PositiveFeedback.md)
 - [PostValue](docs/PostValue.md)
 - [PowerBIWorkspaceResponse](docs/PowerBIWorkspaceResponse.md)
 - [PowerBIWorkspacesResponse](docs/PowerBIWorkspacesResponse.md)
 - [PreviousValue](docs/PreviousValue.md)
 - [ProductBrandingResponse](docs/ProductBrandingResponse.md)
 - [ProductFruitsKBCategoryResponse](docs/ProductFruitsKBCategoryResponse.md)
 - [ProductFruitsKBLanguagesResponse](docs/ProductFruitsKBLanguagesResponse.md)
 - [ProfitTrueDayResponse](docs/ProfitTrueDayResponse.md)
 - [ProfitTrueRoasResponse](docs/ProfitTrueRoasResponse.md)
 - [ProjectInboxEntryResponse](docs/ProjectInboxEntryResponse.md)
 - [ProjectInboxSearchRequest](docs/ProjectInboxSearchRequest.md)
 - [ProjectInboxSearchResponse](docs/ProjectInboxSearchResponse.md)
 - [ProjectInboxUnreadCountResponse](docs/ProjectInboxUnreadCountResponse.md)
 - [ProjectIssueBulkDeleteResponse](docs/ProjectIssueBulkDeleteResponse.md)
 - [ProjectIssueBulkReopenResponse](docs/ProjectIssueBulkReopenResponse.md)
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
 - [PromptCoverageAnalyzeOwnerResponse](docs/PromptCoverageAnalyzeOwnerResponse.md)
 - [PromptCoverageEntryResponse](docs/PromptCoverageEntryResponse.md)
 - [PromptCoverageOwnerRequest](docs/PromptCoverageOwnerRequest.md)
 - [PromptCoverageRecomputeResponse](docs/PromptCoverageRecomputeResponse.md)
 - [PromptCoverageResponse](docs/PromptCoverageResponse.md)
 - [PromptCreateRequest](docs/PromptCreateRequest.md)
 - [PromptKeywordResearch](docs/PromptKeywordResearch.md)
 - [PromptKeywordResearchQuery](docs/PromptKeywordResearchQuery.md)
 - [PromptKeywordResearchView](docs/PromptKeywordResearchView.md)
 - [PromptOptimizerRequest](docs/PromptOptimizerRequest.md)
 - [PromptOwnerCandidateComparisonPageResponse](docs/PromptOwnerCandidateComparisonPageResponse.md)
 - [PromptOwnerCandidateComparisonResponse](docs/PromptOwnerCandidateComparisonResponse.md)
 - [PromptOwnerCandidateContextResponse](docs/PromptOwnerCandidateContextResponse.md)
 - [PromptOwnerCandidateDateRangeResponse](docs/PromptOwnerCandidateDateRangeResponse.md)
 - [PromptOwnerCandidateResponse](docs/PromptOwnerCandidateResponse.md)
 - [PromptOwnerKeywordEvidenceResponse](docs/PromptOwnerKeywordEvidenceResponse.md)
 - [PromptOwnerResponse](docs/PromptOwnerResponse.md)
 - [PromptRefSchema](docs/PromptRefSchema.md)
 - [PromptResearchStatus](docs/PromptResearchStatus.md)
 - [PromptResponse](docs/PromptResponse.md)
 - [PromptSearchRequest](docs/PromptSearchRequest.md)
 - [PromptUpdateRequest](docs/PromptUpdateRequest.md)
 - [ProviderVisibilitySchema](docs/ProviderVisibilitySchema.md)
 - [PublicBrandingResponse](docs/PublicBrandingResponse.md)
 - [PublicStatusIncidentSchema](docs/PublicStatusIncidentSchema.md)
 - [PublicStatusMonitorSchema](docs/PublicStatusMonitorSchema.md)
 - [PublicStatusPageResponse](docs/PublicStatusPageResponse.md)
 - [PublicStatusSubscribeRequest](docs/PublicStatusSubscribeRequest.md)
 - [PublicStatusSubscribeResponse](docs/PublicStatusSubscribeResponse.md)
 - [QuadrantScope](docs/QuadrantScope.md)
 - [QuadrantVisibilityAxis](docs/QuadrantVisibilityAxis.md)
 - [QueryCoverageSort](docs/QueryCoverageSort.md)
 - [QueryDemandRequest](docs/QueryDemandRequest.md)
 - [QueryDemandResult](docs/QueryDemandResult.md)
 - [QueryDemandRow](docs/QueryDemandRow.md)
 - [QuerySimilarityRequest](docs/QuerySimilarityRequest.md)
 - [QuerySimilarityTaskRequest](docs/QuerySimilarityTaskRequest.md)
 - [QueueCancelledResponse](docs/QueueCancelledResponse.md)
 - [QueueRecipientResponse](docs/QueueRecipientResponse.md)
 - [QueuedItemResponse](docs/QueuedItemResponse.md)
 - [RangeFilter](docs/RangeFilter.md)
 - [RankedOpportunity](docs/RankedOpportunity.md)
 - [RankingSwingItem](docs/RankingSwingItem.md)
 - [RankingsEngineResponse](docs/RankingsEngineResponse.md)
 - [RankingsInsight](docs/RankingsInsight.md)
 - [RankingsLicenseResponse](docs/RankingsLicenseResponse.md)
 - [RankingsMetaResponse](docs/RankingsMetaResponse.md)
 - [RankingsReportInfoResponse](docs/RankingsReportInfoResponse.md)
 - [RankingsReportResponse](docs/RankingsReportResponse.md)
 - [RankingsWeekResponse](docs/RankingsWeekResponse.md)
 - [RecentCheckSchema](docs/RecentCheckSchema.md)
 - [RecentChecksResponse](docs/RecentChecksResponse.md)
 - [ReferenceDeltaPercent](docs/ReferenceDeltaPercent.md)
 - [ReferenceValue](docs/ReferenceValue.md)
 - [ReferringDomainsOverviewResponse](docs/ReferringDomainsOverviewResponse.md)
 - [RelationTimelineEntrySchema](docs/RelationTimelineEntrySchema.md)
 - [RelationTimelineResponse](docs/RelationTimelineResponse.md)
 - [ReportScheduleFrequency](docs/ReportScheduleFrequency.md)
 - [RequiredIntegration](docs/RequiredIntegration.md)
 - [ResponseCurvePoint](docs/ResponseCurvePoint.md)
 - [ResponseGetGscHourlyInsight](docs/ResponseGetGscHourlyInsight.md)
 - [RevenueShare](docs/RevenueShare.md)
 - [RobotsAnalysisSchema](docs/RobotsAnalysisSchema.md)
 - [RobotsBotConflictSchema](docs/RobotsBotConflictSchema.md)
 - [RobotsBotSchema](docs/RobotsBotSchema.md)
 - [Role](docs/Role.md)
 - [RunOutcome](docs/RunOutcome.md)
 - [RunStatus](docs/RunStatus.md)
 - [RunTrigger](docs/RunTrigger.md)
 - [RunnerActivityEventRequest](docs/RunnerActivityEventRequest.md)
 - [RunnerClaimResponse](docs/RunnerClaimResponse.md)
 - [RunnerHeartbeatRequest](docs/RunnerHeartbeatRequest.md)
 - [RunnerListResponse](docs/RunnerListResponse.md)
 - [RunnerLogRequest](docs/RunnerLogRequest.md)
 - [RunnerPriorityEntry](docs/RunnerPriorityEntry.md)
 - [RunnerPriorityEntryResponse](docs/RunnerPriorityEntryResponse.md)
 - [RunnerRegisterRequest](docs/RunnerRegisterRequest.md)
 - [RunnerRegisterResponse](docs/RunnerRegisterResponse.md)
 - [RunnerResponse](docs/RunnerResponse.md)
 - [RunnerResultRequest](docs/RunnerResultRequest.md)
 - [SanitizedFaqItem](docs/SanitizedFaqItem.md)
 - [SaturationDayResponse](docs/SaturationDayResponse.md)
 - [SaturationResponse](docs/SaturationResponse.md)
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
 - [ScheduledPrompt](docs/ScheduledPrompt.md)
 - [ScheduledPromptCalendarOccurrence](docs/ScheduledPromptCalendarOccurrence.md)
 - [ScheduledPromptCalendarResponse](docs/ScheduledPromptCalendarResponse.md)
 - [ScheduledPromptCreateRequest](docs/ScheduledPromptCreateRequest.md)
 - [ScheduledPromptListResponse](docs/ScheduledPromptListResponse.md)
 - [ScheduledPromptRun](docs/ScheduledPromptRun.md)
 - [ScheduledPromptRunListResponse](docs/ScheduledPromptRunListResponse.md)
 - [ScheduledPromptStatus](docs/ScheduledPromptStatus.md)
 - [ScheduledPromptUpdateRequest](docs/ScheduledPromptUpdateRequest.md)
 - [ScopeSupport](docs/ScopeSupport.md)
 - [ScreenshotRequest](docs/ScreenshotRequest.md)
 - [ScreenshotResponse](docs/ScreenshotResponse.md)
 - [SearchLengthBand](docs/SearchLengthBand.md)
 - [SearchType](docs/SearchType.md)
 - [SegmentAxis](docs/SegmentAxis.md)
 - [SegmentRuleCombinator](docs/SegmentRuleCombinator.md)
 - [SegmentRuleOperator](docs/SegmentRuleOperator.md)
 - [SemanticCluster](docs/SemanticCluster.md)
 - [SemanticDomainLegendEntry](docs/SemanticDomainLegendEntry.md)
 - [SemanticEdge](docs/SemanticEdge.md)
 - [SemanticMapMeta](docs/SemanticMapMeta.md)
 - [SemanticMapRegenerateRequest](docs/SemanticMapRegenerateRequest.md)
 - [SemanticMapRegenerateResponse](docs/SemanticMapRegenerateResponse.md)
 - [SemanticMapResponse](docs/SemanticMapResponse.md)
 - [SemanticMapStatus](docs/SemanticMapStatus.md)
 - [SemanticMapStatusResponse](docs/SemanticMapStatusResponse.md)
 - [SemanticPoint](docs/SemanticPoint.md)
 - [SemanticPointType](docs/SemanticPointType.md)
 - [SemanticScatterDomainScore](docs/SemanticScatterDomainScore.md)
 - [SendAudiencePreviewRequest](docs/SendAudiencePreviewRequest.md)
 - [SendAudienceResponse](docs/SendAudienceResponse.md)
 - [SendDeliveryResponse](docs/SendDeliveryResponse.md)
 - [SendLaunchRequest](docs/SendLaunchRequest.md)
 - [SendLaunchResponse](docs/SendLaunchResponse.md)
 - [SendRecipientResponse](docs/SendRecipientResponse.md)
 - [SendSkippedResponse](docs/SendSkippedResponse.md)
 - [SendSummaryResponse](docs/SendSummaryResponse.md)
 - [SequenceStepRequest](docs/SequenceStepRequest.md)
 - [SequenceStepResponse](docs/SequenceStepResponse.md)
 - [SerpSearchRequest](docs/SerpSearchRequest.md)
 - [SerpSearchRequests](docs/SerpSearchRequests.md)
 - [SerpVolumeRequest](docs/SerpVolumeRequest.md)
 - [SessionChartsRequest](docs/SessionChartsRequest.md)
 - [SessionChartsRequestPagination](docs/SessionChartsRequestPagination.md)
 - [SessionImprovementAnnotation](docs/SessionImprovementAnnotation.md)
 - [ShopLocaleSchema](docs/ShopLocaleSchema.md)
 - [ShopRedactPayload](docs/ShopRedactPayload.md)
 - [ShopifyIntegrationResponse](docs/ShopifyIntegrationResponse.md)
 - [ShoppingPlacement](docs/ShoppingPlacement.md)
 - [SiteAuditAnchorAlignmentResponse](docs/SiteAuditAnchorAlignmentResponse.md)
 - [SiteAuditAnchorTargetSchema](docs/SiteAuditAnchorTargetSchema.md)
 - [SiteAuditAnchorTermSchema](docs/SiteAuditAnchorTermSchema.md)
 - [SiteAuditAnchorTextsResponse](docs/SiteAuditAnchorTextsResponse.md)
 - [SiteAuditAnchorThemeSchema](docs/SiteAuditAnchorThemeSchema.md)
 - [SiteAuditConfirmRequest](docs/SiteAuditConfirmRequest.md)
 - [SiteAuditCorrelationSchema](docs/SiteAuditCorrelationSchema.md)
 - [SiteAuditDepthBandSchema](docs/SiteAuditDepthBandSchema.md)
 - [SiteAuditEquityBandSchema](docs/SiteAuditEquityBandSchema.md)
 - [SiteAuditInternalLinksResponse](docs/SiteAuditInternalLinksResponse.md)
 - [SiteAuditIssueCountSchema](docs/SiteAuditIssueCountSchema.md)
 - [SiteAuditIssuePageSchema](docs/SiteAuditIssuePageSchema.md)
 - [SiteAuditIssuesResponse](docs/SiteAuditIssuesResponse.md)
 - [SiteAuditLinkAttributeSchema](docs/SiteAuditLinkAttributeSchema.md)
 - [SiteAuditLinkDriftBandSchema](docs/SiteAuditLinkDriftBandSchema.md)
 - [SiteAuditLinkDriftPerformanceSchema](docs/SiteAuditLinkDriftPerformanceSchema.md)
 - [SiteAuditLinkOpportunitySchema](docs/SiteAuditLinkOpportunitySchema.md)
 - [SiteAuditLinkPointSchema](docs/SiteAuditLinkPointSchema.md)
 - [SiteAuditLinkSchema](docs/SiteAuditLinkSchema.md)
 - [SiteAuditLinksResponse](docs/SiteAuditLinksResponse.md)
 - [SiteAuditLivePageSchema](docs/SiteAuditLivePageSchema.md)
 - [SiteAuditLiveResponse](docs/SiteAuditLiveResponse.md)
 - [SiteAuditOutboundDomainSchema](docs/SiteAuditOutboundDomainSchema.md)
 - [SiteAuditOutboundDomainsResponse](docs/SiteAuditOutboundDomainsResponse.md)
 - [SiteAuditOverviewResponse](docs/SiteAuditOverviewResponse.md)
 - [SiteAuditPageSchema](docs/SiteAuditPageSchema.md)
 - [SiteAuditPagesResponse](docs/SiteAuditPagesResponse.md)
 - [SiteAuditParamsSchema](docs/SiteAuditParamsSchema.md)
 - [SiteAuditPlacementCountSchema](docs/SiteAuditPlacementCountSchema.md)
 - [SiteAuditQuoteRequest](docs/SiteAuditQuoteRequest.md)
 - [SiteAuditQuoteResponse](docs/SiteAuditQuoteResponse.md)
 - [SiteAuditResponseBucketSchema](docs/SiteAuditResponseBucketSchema.md)
 - [SiteAuditResponseTimesResponse](docs/SiteAuditResponseTimesResponse.md)
 - [SiteAuditRuleLinkDriftBandSchema](docs/SiteAuditRuleLinkDriftBandSchema.md)
 - [SiteAuditRuleLinkDriftResponse](docs/SiteAuditRuleLinkDriftResponse.md)
 - [SiteAuditRuleLinkSchema](docs/SiteAuditRuleLinkSchema.md)
 - [SiteAuditRuleLinkTrafficCellSchema](docs/SiteAuditRuleLinkTrafficCellSchema.md)
 - [SiteAuditRuleLinksResponse](docs/SiteAuditRuleLinksResponse.md)
 - [SiteAuditRunSchema](docs/SiteAuditRunSchema.md)
 - [SiteAuditRunsResponse](docs/SiteAuditRunsResponse.md)
 - [SiteAuditSignalCorrelationSchema](docs/SiteAuditSignalCorrelationSchema.md)
 - [SiteAuditSignalCorrelationsResponse](docs/SiteAuditSignalCorrelationsResponse.md)
 - [SiteAuditSignalPageSchema](docs/SiteAuditSignalPageSchema.md)
 - [SiteAuditSignalPagesResponse](docs/SiteAuditSignalPagesResponse.md)
 - [SiteAuditSitemapDiscoveryResponse](docs/SiteAuditSitemapDiscoveryResponse.md)
 - [SiteAuditSitemapFileSchema](docs/SiteAuditSitemapFileSchema.md)
 - [SiteAuditSitemapReadRequest](docs/SiteAuditSitemapReadRequest.md)
 - [SiteAuditStopResponse](docs/SiteAuditStopResponse.md)
 - [SiteAuditTermSchema](docs/SiteAuditTermSchema.md)
 - [SiteAuditVocabularyResponse](docs/SiteAuditVocabularyResponse.md)
 - [SiteAuditVocabularyTermSchema](docs/SiteAuditVocabularyTermSchema.md)
 - [SiteHealthBotAccessSchema](docs/SiteHealthBotAccessSchema.md)
 - [SiteHealthCheckSchema](docs/SiteHealthCheckSchema.md)
 - [SiteHealthCruxSchema](docs/SiteHealthCruxSchema.md)
 - [SiteHealthFixSchema](docs/SiteHealthFixSchema.md)
 - [SiteHealthLlmsTxtSchema](docs/SiteHealthLlmsTxtSchema.md)
 - [SiteHealthPageSchema](docs/SiteHealthPageSchema.md)
 - [SiteHealthPillarScoreSchema](docs/SiteHealthPillarScoreSchema.md)
 - [SiteHealthReportSchema](docs/SiteHealthReportSchema.md)
 - [SiteHealthRobotsSchema](docs/SiteHealthRobotsSchema.md)
 - [SiteHealthSitemapSchema](docs/SiteHealthSitemapSchema.md)
 - [SiteHealthSitemapSectionSchema](docs/SiteHealthSitemapSectionSchema.md)
 - [SiteOperatorPolarity](docs/SiteOperatorPolarity.md)
 - [SitemapTreeNode](docs/SitemapTreeNode.md)
 - [SlaTargetPct](docs/SlaTargetPct.md)
 - [SlackChannelResponse](docs/SlackChannelResponse.md)
 - [SlackWorkspaceResponse](docs/SlackWorkspaceResponse.md)
 - [SmtpEncryption](docs/SmtpEncryption.md)
 - [SortDirection](docs/SortDirection.md)
 - [Source](docs/Source.md)
 - [SourceMetricsState](docs/SourceMetricsState.md)
 - [SourceOverviewResponse](docs/SourceOverviewResponse.md)
 - [SourceRefSchema](docs/SourceRefSchema.md)
 - [SourceType](docs/SourceType.md)
 - [StartDate](docs/StartDate.md)
 - [StatusFilter](docs/StatusFilter.md)
 - [StatusPageCreateRequest](docs/StatusPageCreateRequest.md)
 - [StatusPageListResponse](docs/StatusPageListResponse.md)
 - [StatusPageSchema](docs/StatusPageSchema.md)
 - [StatusPageSubscriberListResponse](docs/StatusPageSubscriberListResponse.md)
 - [StatusPageSubscriberSchema](docs/StatusPageSubscriberSchema.md)
 - [StatusPageUpdateRequest](docs/StatusPageUpdateRequest.md)
 - [StrikingDistanceAction](docs/StrikingDistanceAction.md)
 - [StrikingDistanceEffort](docs/StrikingDistanceEffort.md)
 - [StrikingDistanceSort](docs/StrikingDistanceSort.md)
 - [StrikingDistanceValueSource](docs/StrikingDistanceValueSource.md)
 - [SubscriptionPlan](docs/SubscriptionPlan.md)
 - [SuggestionResponse](docs/SuggestionResponse.md)
 - [SuggestionStatus](docs/SuggestionStatus.md)
 - [SummedValue](docs/SummedValue.md)
 - [SwapShareSchema](docs/SwapShareSchema.md)
 - [SystemMessageMetadata](docs/SystemMessageMetadata.md)
 - [TagCreateRequest](docs/TagCreateRequest.md)
 - [TagFilter](docs/TagFilter.md)
 - [TagResponse](docs/TagResponse.md)
 - [TagSearchRequest](docs/TagSearchRequest.md)
 - [TagUpdateRequest](docs/TagUpdateRequest.md)
 - [Tags](docs/Tags.md)
 - [TaskResponse](docs/TaskResponse.md)
 - [TaskStatus](docs/TaskStatus.md)
 - [TeamPreview](docs/TeamPreview.md)
 - [TechnicalHealthResponse](docs/TechnicalHealthResponse.md)
 - [TechnicalHealthSchema](docs/TechnicalHealthSchema.md)
 - [TermFilter](docs/TermFilter.md)
 - [TermsFilter](docs/TermsFilter.md)
 - [TlsCertificateSchema](docs/TlsCertificateSchema.md)
 - [TodoItem](docs/TodoItem.md)
 - [ToolCallFeedbackResponse](docs/ToolCallFeedbackResponse.md)
 - [ToolFeedback](docs/ToolFeedback.md)
 - [TotalFeedback](docs/TotalFeedback.md)
 - [TradeOutcome](docs/TradeOutcome.md)
 - [TrafficPoint](docs/TrafficPoint.md)
 - [TrailingSlashStyle](docs/TrailingSlashStyle.md)
 - [TransactionType](docs/TransactionType.md)
 - [TranscriptTaskRequest](docs/TranscriptTaskRequest.md)
 - [TranslationGapSchema](docs/TranslationGapSchema.md)
 - [TranslationGapsResponse](docs/TranslationGapsResponse.md)
 - [TrendDirection](docs/TrendDirection.md)
 - [TriggerResponse](docs/TriggerResponse.md)
 - [TriggerType](docs/TriggerType.md)
 - [UiElementAssistantRequest](docs/UiElementAssistantRequest.md)
 - [UiElementAssistantVariable](docs/UiElementAssistantVariable.md)
 - [UptimeAlertChannelRequest](docs/UptimeAlertChannelRequest.md)
 - [UptimeAlertChannelSchema](docs/UptimeAlertChannelSchema.md)
 - [UptimeAlertChannelTestRequest](docs/UptimeAlertChannelTestRequest.md)
 - [UptimeBadgeResponse](docs/UptimeBadgeResponse.md)
 - [UptimeCheckCountsResponse](docs/UptimeCheckCountsResponse.md)
 - [UptimeDailyStatusResponse](docs/UptimeDailyStatusResponse.md)
 - [UptimeDayOverviewResponse](docs/UptimeDayOverviewResponse.md)
 - [UptimeDayStatusSchema](docs/UptimeDayStatusSchema.md)
 - [UptimeHeartbeatCreateRequest](docs/UptimeHeartbeatCreateRequest.md)
 - [UptimeHeartbeatListResponse](docs/UptimeHeartbeatListResponse.md)
 - [UptimeHeartbeatSchema](docs/UptimeHeartbeatSchema.md)
 - [UptimeHeartbeatUpdateRequest](docs/UptimeHeartbeatUpdateRequest.md)
 - [UptimeIncidentCommentRequest](docs/UptimeIncidentCommentRequest.md)
 - [UptimeIncidentSchema](docs/UptimeIncidentSchema.md)
 - [UptimeIncidentsResponse](docs/UptimeIncidentsResponse.md)
 - [UptimeIntervalStatusSchema](docs/UptimeIntervalStatusSchema.md)
 - [UptimeIntradayStatusResponse](docs/UptimeIntradayStatusResponse.md)
 - [UptimeMaintenanceWindowCreateRequest](docs/UptimeMaintenanceWindowCreateRequest.md)
 - [UptimeMaintenanceWindowListResponse](docs/UptimeMaintenanceWindowListResponse.md)
 - [UptimeMaintenanceWindowSchema](docs/UptimeMaintenanceWindowSchema.md)
 - [UptimeMaintenanceWindowUpdateRequest](docs/UptimeMaintenanceWindowUpdateRequest.md)
 - [UptimeMonitorCreateRequest](docs/UptimeMonitorCreateRequest.md)
 - [UptimeMonitorListResponse](docs/UptimeMonitorListResponse.md)
 - [UptimeMonitorSchema](docs/UptimeMonitorSchema.md)
 - [UptimeMonitorUpdateRequest](docs/UptimeMonitorUpdateRequest.md)
 - [UptimeOverviewResponse](docs/UptimeOverviewResponse.md)
 - [UptimeSlaReportMonitorSchema](docs/UptimeSlaReportMonitorSchema.md)
 - [UptimeSlaReportResponse](docs/UptimeSlaReportResponse.md)
 - [UptimeSummariesResponse](docs/UptimeSummariesResponse.md)
 - [UptimeSummarySchema](docs/UptimeSummarySchema.md)
 - [UptimeTimeseriesPointSchema](docs/UptimeTimeseriesPointSchema.md)
 - [UptimeTimeseriesResponse](docs/UptimeTimeseriesResponse.md)
 - [UptimeTransactionAssertRequest](docs/UptimeTransactionAssertRequest.md)
 - [UptimeTransactionExtractRequest](docs/UptimeTransactionExtractRequest.md)
 - [UptimeTransactionStepRequest](docs/UptimeTransactionStepRequest.md)
 - [UrlScreenshotResponse](docs/UrlScreenshotResponse.md)
 - [UserDocumentStatus](docs/UserDocumentStatus.md)
 - [UserResponse](docs/UserResponse.md)
 - [UserSearchResultResponse](docs/UserSearchResultResponse.md)
 - [V3ExclusiveGroupResponse](docs/V3ExclusiveGroupResponse.md)
 - [V3ToolListResponse](docs/V3ToolListResponse.md)
 - [V3ToolParameterResponse](docs/V3ToolParameterResponse.md)
 - [V3ToolResponse](docs/V3ToolResponse.md)
 - [ValidationError](docs/ValidationError.md)
 - [ValidationErrorLocInner](docs/ValidationErrorLocInner.md)
 - [Value](docs/Value.md)
 - [Value1](docs/Value1.md)
 - [Value2](docs/Value2.md)
 - [Value2AnyOfInner](docs/Value2AnyOfInner.md)
 - [Value3](docs/Value3.md)
 - [ValueBasis](docs/ValueBasis.md)
 - [ValueSource](docs/ValueSource.md)
 - [VectorDocumentResponse](docs/VectorDocumentResponse.md)
 - [VectorDocumentType](docs/VectorDocumentType.md)
 - [VectorDocumentsTaskResponse](docs/VectorDocumentsTaskResponse.md)
 - [VimeoUploadRequest](docs/VimeoUploadRequest.md)
 - [VimeoUploadResponse](docs/VimeoUploadResponse.md)
 - [WarehousePlatform](docs/WarehousePlatform.md)
 - [WaterfallAltitude](docs/WaterfallAltitude.md)
 - [WaterfallBucket](docs/WaterfallBucket.md)
 - [WaterfallWarning](docs/WaterfallWarning.md)
 - [WatermarkFindingSchema](docs/WatermarkFindingSchema.md)
 - [WeatherAttribute](docs/WeatherAttribute.md)
 - [WeatherBucket](docs/WeatherBucket.md)
 - [WebMcpToolSchema](docs/WebMcpToolSchema.md)
 - [WebVitalsSensitivityMetricResponse](docs/WebVitalsSensitivityMetricResponse.md)
 - [WebVitalsSensitivityResponse](docs/WebVitalsSensitivityResponse.md)
 - [WebhookTriggerRotateRequest](docs/WebhookTriggerRotateRequest.md)
 - [WebhookTriggerUrlResponse](docs/WebhookTriggerUrlResponse.md)
 - [WindowMeasurementSchema](docs/WindowMeasurementSchema.md)
 - [WindowPreset](docs/WindowPreset.md)
 - [WindowStatus](docs/WindowStatus.md)
 - [WinningPassageSchema](docs/WinningPassageSchema.md)
 - [WixMemberResponse](docs/WixMemberResponse.md)
 - [WixMembersResponse](docs/WixMembersResponse.md)
 - [WordPressCategoryResponse](docs/WordPressCategoryResponse.md)
 - [WordPressSiteResponse](docs/WordPressSiteResponse.md)
 - [WordPressTagsResponse](docs/WordPressTagsResponse.md)
 - [WorkspaceCreateRequest](docs/WorkspaceCreateRequest.md)
 - [WorkspaceCreditAlertThresholdRequest](docs/WorkspaceCreditAlertThresholdRequest.md)
 - [WorkspaceCreditLimitRequest](docs/WorkspaceCreditLimitRequest.md)
 - [WorkspaceInvitationAcceptResponse](docs/WorkspaceInvitationAcceptResponse.md)
 - [WorkspaceInvitationKind](docs/WorkspaceInvitationKind.md)
 - [WorkspaceInvitationResponse](docs/WorkspaceInvitationResponse.md)
 - [WorkspaceModelBulkDeleteRequest](docs/WorkspaceModelBulkDeleteRequest.md)
 - [WorkspaceModelConfigEntry](docs/WorkspaceModelConfigEntry.md)
 - [WorkspaceModelCreateRequest](docs/WorkspaceModelCreateRequest.md)
 - [WorkspaceModelResponse](docs/WorkspaceModelResponse.md)
 - [WorkspaceModelSearchRequest](docs/WorkspaceModelSearchRequest.md)
 - [WorkspaceModelUpdateRequest](docs/WorkspaceModelUpdateRequest.md)
 - [WorkspaceOptionResponse](docs/WorkspaceOptionResponse.md)
 - [WorkspaceOverviewItemResponse](docs/WorkspaceOverviewItemResponse.md)
 - [WorkspaceOverviewPeriod](docs/WorkspaceOverviewPeriod.md)
 - [WorkspaceOverviewTotalsResponse](docs/WorkspaceOverviewTotalsResponse.md)
 - [WorkspaceQueueSummaryResponse](docs/WorkspaceQueueSummaryResponse.md)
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
 - [YoyMeasurementSchema](docs/YoyMeasurementSchema.md)
 - [YoyStatus](docs/YoyStatus.md)
 - [ZendeskKBCategoryResponse](docs/ZendeskKBCategoryResponse.md)
 - [ZendeskKBLabelResponse](docs/ZendeskKBLabelResponse.md)
 - [ZendeskKBLocalesResponse](docs/ZendeskKBLocalesResponse.md)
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

