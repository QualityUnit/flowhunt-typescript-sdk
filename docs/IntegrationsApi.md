# IntegrationsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**completeIntegrationCallback**](#completeintegrationcallback) | **POST** /v2/integrations/{slug}/complete | Complete Integration Callback|
|[**contentUpdated**](#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated|
|[**createIntegration**](#createintegration) | **POST** /v2/integrations/{slug}/integrate | Create Integration|
|[**customerDataRequest**](#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request|
|[**customerRedact**](#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact|
|[**deleteIntegration**](#deleteintegration) | **DELETE** /v2/integrations/{slug}/{integration_id} | Delete Integration|
|[**deleteJiraWebhook**](#deletejirawebhook) | **DELETE** /v2/integrations/atlassian/jira/webhooks/{webhook_id} | Delete Jira Webhook|
|[**getActors**](#getactors) | **GET** /v2/integrations/hubspot/actors/ | Get Actors|
|[**getAirtableBases**](#getairtablebases) | **GET** /v2/integrations/airtable/ | Get Airtable Bases|
|[**getAirtableTables**](#getairtabletables) | **GET** /v2/integrations/airtable/bases/{base_id}/tables | Get Airtable Tables|
|[**getAllIntegrations**](#getallintegrations) | **GET** /v2/integrations/all | Get All Integrations|
|[**getAllowedDirectories**](#getalloweddirectories) | **GET** /v2/integrations/google/allowed_directories | Get Allowed Directories|
|[**getAsanaProjectTasks**](#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks|
|[**getAsanaProjects**](#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects|
|[**getAsanaUsers**](#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users|
|[**getAsanaWorkspaces**](#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces|
|[**getBranches**](#getbranches) | **GET** /v2/integrations/gitlab/branches | Get Branches|
|[**getCalendars**](#getcalendars) | **GET** /v2/integrations/google/calendar | Get Calendars|
|[**getClickupSpaces**](#getclickupspaces) | **GET** /v2/integrations/clickup/{integration_id}/spaces | Get Clickup Spaces|
|[**getClickupWorkspaces**](#getclickupworkspaces) | **GET** /v2/integrations/clickup/ | Get Clickup Workspaces|
|[**getConfluencePages**](#getconfluencepages) | **GET** /v2/integrations/atlassian/confluence/spaces/{space_key}/pages | Get Confluence Pages|
|[**getConfluenceSpaces**](#getconfluencespaces) | **GET** /v2/integrations/atlassian/confluence/spaces | Get Confluence Spaces|
|[**getDriveFolders**](#getdrivefolders) | **GET** /v2/integrations/google/drive_folders | Get Drive Folders|
|[**getHubspotCustomChannelConnect**](#gethubspotcustomchannelconnect) | **GET** /v2/integrations/hubspot_custom_channel_connect | Get Hubspot Custom Channel Connect|
|[**getIntegration**](#getintegration) | **GET** /v2/integrations/{slug}/{integration_id} | Get Integration|
|[**getJiraAssignees**](#getjiraassignees) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/assignees | Get Jira Assignees|
|[**getJiraIssues**](#getjiraissues) | **GET** /v2/integrations/atlassian/jira/projects/{project_key}/issues | Get Jira Issues|
|[**getJiraProjects**](#getjiraprojects) | **GET** /v2/integrations/atlassian/jira/projects | Get Jira Projects|
|[**getJiraTransitions**](#getjiratransitions) | **GET** /v2/integrations/atlassian/jira/issues/{issue_key}/transitions | Get Jira Transitions|
|[**getMembers**](#getmembers) | **GET** /v2/integrations/wix/members | Get Members|
|[**getPickerToken**](#getpickertoken) | **GET** /v2/integrations/google/picker_token | Get Picker Token|
|[**getPowerbiWorkspaces**](#getpowerbiworkspaces) | **GET** /v2/integrations/powerbi/workspaces | Get Powerbi Workspaces|
|[**getProfileInformation**](#getprofileinformation) | **GET** /v2/integrations/instagram/profile_information | Get Profile Information|
|[**getProjects**](#getprojects) | **GET** /v2/integrations/gitlab/projects | Get Projects|
|[**getRepos**](#getrepos) | **GET** /v2/integrations/github/repos | Get Repos|
|[**getSheets**](#getsheets) | **GET** /v2/integrations/google/sheets/{document_id} | Get Sheets|
|[**getShopify**](#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify|
|[**getSlackChannels**](#getslackchannels) | **GET** /v2/integrations/slack/{slack_team_id}/channels | Get Slack Channels|
|[**getSlackWorkspaces**](#getslackworkspaces) | **GET** /v2/integrations/slack/ | Get Slack Workspaces|
|[**getWordpressPostCategories**](#getwordpresspostcategories) | **GET** /v2/integrations/wordpress/{integration_id}/categories | Get Wordpress Post Categories|
|[**getWordpressPostTags**](#getwordpressposttags) | **GET** /v2/integrations/wordpress/{integration_id}/tags | Get Wordpress Post Tags|
|[**getWordpressSites**](#getwordpresssites) | **GET** /v2/integrations/wordpress/sites | Get Wordpress Sites|
|[**integrationAuthorize**](#integrationauthorize) | **GET** /v2/integrations/{slug}/authorize | Integration Authorize|
|[**integrationCallback**](#integrationcallback) | **GET** /v2/integrations/{slug}/callback | Integration Callback|
|[**listJiraWebhooks**](#listjirawebhooks) | **GET** /v2/integrations/atlassian/jira/webhooks | List Jira Webhooks|
|[**listProductFruitsKbCategories**](#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories|
|[**listProductFruitsKbLanguages**](#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages|
|[**listZendeskKbCategories**](#listzendeskkbcategories) | **GET** /v2/integrations/zendesk/kb/categories | List Zendesk Kb Categories|
|[**listZendeskKbLabels**](#listzendeskkblabels) | **GET** /v2/integrations/zendesk/kb/labels | List Zendesk Kb Labels|
|[**listZendeskKbLocales**](#listzendeskkblocales) | **GET** /v2/integrations/zendesk/kb/locales | List Zendesk Kb Locales|
|[**listZendeskKbSections**](#listzendeskkbsections) | **GET** /v2/integrations/zendesk/kb/sections | List Zendesk Kb Sections|
|[**messagingWebhook**](#messagingwebhook) | **POST** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook|
|[**messagingWebhookHead**](#messagingwebhookhead) | **HEAD** /v2/integrations/zendesk_channel/messaging_webhook | Messaging Webhook Head|
|[**resolveIntegrationGatewayToken**](#resolveintegrationgatewaytoken) | **GET** /v2/integrations/integrate/gateway/{token} | Resolve an integration gateway token|
|[**searchIntegrations**](#searchintegrations) | **POST** /v2/integrations/{slug} | Search Integrations|
|[**shopRedact**](#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact|
|[**updateAdminConsent**](#updateadminconsent) | **POST** /v2/integrations/microsoft_entra_id/admin_consent | Update Admin Consent|
|[**updateAllowedDirectories**](#updatealloweddirectories) | **PUT** /v2/integrations/google/allowed_directories | Update Allowed Directories|

# **completeIntegrationCallback**
> IntegrationFlowResponse completeIntegrationCallback(integrationCallbackCompleteRequest)


### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    IntegrationCallbackCompleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let integrationCallbackCompleteRequest: IntegrationCallbackCompleteRequest; //

const { status, data } = await apiInstance.completeIntegrationCallback(
    slug,
    integrationCallbackCompleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationCallbackCompleteRequest** | **IntegrationCallbackCompleteRequest**|  | |
| **slug** | **IntegrationSlug** |  | defaults to undefined|


### Return type

**IntegrationFlowResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **contentUpdated**
> any contentUpdated(contentUpdatePayload)

Queue a re-apply for a product, collection, page or article that changed.  An unknown topic is acknowledged and dropped rather than refused, so a subscription added on the Shopify side ahead of a deploy does not pile up retries.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    ContentUpdatePayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let contentUpdatePayload: ContentUpdatePayload; //
let xShopifyTopic: string; // (optional) (default to '')
let xShopifyShopDomain: string; // (optional) (default to '')
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.contentUpdated(
    contentUpdatePayload,
    xShopifyTopic,
    xShopifyShopDomain,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **contentUpdatePayload** | **ContentUpdatePayload**|  | |
| **xShopifyTopic** | [**string**] |  | (optional) defaults to ''|
| **xShopifyShopDomain** | [**string**] |  | (optional) defaults to ''|
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createIntegration**
> IntegrationFlowResponse createIntegration()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let workspaceId: string; // (default to undefined)
let redirectUri: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.createIntegration(
    slug,
    workspaceId,
    redirectUri
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | **IntegrationSlug** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **redirectUri** | [**string**] |  | (optional) defaults to undefined|


### Return type

**IntegrationFlowResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customerDataRequest**
> any customerDataRequest(customerDataRequestPayload)

Handle a ``customers/data_request`` webhook from Shopify.  Called when a shopper asks the store owner for the data an app holds on them.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    CustomerDataRequestPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let customerDataRequestPayload: CustomerDataRequestPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.customerDataRequest(
    customerDataRequestPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customerDataRequestPayload** | **CustomerDataRequestPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customerRedact**
> any customerRedact(customerRedactPayload)

Handle a ``customers/redact`` webhook from Shopify.  Called when a shopper asks for their data to be erased.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    CustomerRedactPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let customerRedactPayload: CustomerRedactPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.customerRedact(
    customerRedactPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customerRedactPayload** | **CustomerRedactPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteIntegration**
> Completed deleteIntegration()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let disconnectAmicited: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.deleteIntegration(
    slug,
    integrationId,
    workspaceId,
    disconnectAmicited
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | **IntegrationSlug** |  | defaults to undefined|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **disconnectAmicited** | [**boolean**] |  | (optional) defaults to false|


### Return type

**Completed**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteJiraWebhook**
> deleteJiraWebhook()

Delete a registered Jira webhook by ID.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let webhookId: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteJiraWebhook(
    webhookId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **webhookId** | [**number**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getActors**
> HubSpotActorsResponse getActors()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getActors(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**HubSpotActorsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAirtableBases**
> AirtableBasesResponse getAirtableBases()

Get all Airtable bases accessible through the workspace\'s Airtable integration.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAirtableBases(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AirtableBasesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAirtableTables**
> AirtableTablesResponse getAirtableTables()

Get all tables for a specific Airtable base.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let baseId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAirtableTables(
    baseId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **baseId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AirtableTablesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAllIntegrations**
> Array<IntegrationResponse> getAllIntegrations()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAllIntegrations(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<IntegrationResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAllowedDirectories**
> GoogleAllowedDirectoriesResponse getAllowedDirectories()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAllowedDirectories(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GoogleAllowedDirectoriesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAsanaProjectTasks**
> Array<AsanaTaskResponse> getAsanaProjectTasks()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let projectGid: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaProjectTasks(
    integrationId,
    projectGid,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **projectGid** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaTaskResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAsanaProjects**
> Array<AsanaProjectResponse> getAsanaProjects()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaProjects(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaProjectResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAsanaUsers**
> Array<AsanaUserResponse> getAsanaUsers()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaUsers(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaUserResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getAsanaWorkspaces**
> Array<AsanaWorkspaceResponse> getAsanaWorkspaces()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaWorkspaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaWorkspaceResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getBranches**
> GitLabBranchesResponse getBranches()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)
let projectId: string; // (default to undefined)

const { status, data } = await apiInstance.getBranches(
    workspaceId,
    projectId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **projectId** | [**string**] |  | defaults to undefined|


### Return type

**GitLabBranchesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getCalendars**
> GoogleCalendarsResponse getCalendars()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getCalendars(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GoogleCalendarsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getClickupSpaces**
> Array<ClickUpSpaceResponse> getClickupSpaces()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getClickupSpaces(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ClickUpSpaceResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getClickupWorkspaces**
> Array<ClickUpWorkspaceResponse> getClickupWorkspaces()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getClickupWorkspaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ClickUpWorkspaceResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConfluencePages**
> ConfluencePagesResponse getConfluencePages()

Get all pages in a Confluence space.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let spaceKey: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getConfluencePages(
    spaceKey,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **spaceKey** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ConfluencePagesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getConfluenceSpaces**
> ConfluenceSpacesResponse getConfluenceSpaces()

Get all Confluence spaces accessible through the workspace\'s Atlassian integration.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getConfluenceSpaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ConfluenceSpacesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getDriveFolders**
> GoogleDriveFoldersResponse getDriveFolders()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getDriveFolders(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GoogleDriveFoldersResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHubspotCustomChannelConnect**
> any getHubspotCustomChannelConnect()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

const { status, data } = await apiInstance.getHubspotCustomChannelConnect();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getIntegration**
> IntegrationDetailResponse getIntegration()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getIntegration(
    slug,
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | **IntegrationSlug** |  | defaults to undefined|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**IntegrationDetailResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getJiraAssignees**
> JiraAssigneesResponse getJiraAssignees()

Get assignable users for a Jira project.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let projectKey: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getJiraAssignees(
    projectKey,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectKey** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**JiraAssigneesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getJiraIssues**
> JiraIssuesResponse getJiraIssues()

Get issues for a Jira project.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let projectKey: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getJiraIssues(
    projectKey,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectKey** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**JiraIssuesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getJiraProjects**
> JiraProjectsResponse getJiraProjects()

Get all Jira projects accessible through the workspace\'s Atlassian integration.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getJiraProjects(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**JiraProjectsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getJiraTransitions**
> JiraTransitionsResponse getJiraTransitions()

Get available transitions for a Jira issue.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let issueKey: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getJiraTransitions(
    issueKey,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **issueKey** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**JiraTransitionsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getMembers**
> WixMembersResponse getMembers()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getMembers(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WixMembersResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPickerToken**
> GooglePickerTokenResponse getPickerToken()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getPickerToken(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GooglePickerTokenResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPowerbiWorkspaces**
> PowerBIWorkspacesResponse getPowerbiWorkspaces()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getPowerbiWorkspaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**PowerBIWorkspacesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getProfileInformation**
> InstagramProfileInformationResponse getProfileInformation()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getProfileInformation(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**InstagramProfileInformationResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getProjects**
> GitLabProjectsResponse getProjects()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getProjects(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GitLabProjectsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getRepos**
> GitHubReposResponse getRepos()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getRepos(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GitHubReposResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSheets**
> GoogleSheetsResponse getSheets()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let documentId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getSheets(
    documentId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **documentId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GoogleSheetsResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getShopify**
> ShopifyIntegrationResponse getShopify()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getShopify(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ShopifyIntegrationResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSlackChannels**
> Array<SlackChannelResponse> getSlackChannels()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slackTeamId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let types: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSlackChannels(
    slackTeamId,
    workspaceId,
    types
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slackTeamId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **types** | [**string**] |  | (optional) defaults to undefined|


### Return type

**Array<SlackChannelResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getSlackWorkspaces**
> Array<SlackWorkspaceResponse> getSlackWorkspaces()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getSlackWorkspaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SlackWorkspaceResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWordpressPostCategories**
> Array<WordPressCategoryResponse> getWordpressPostCategories()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWordpressPostCategories(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WordPressCategoryResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWordpressPostTags**
> Array<WordPressTagsResponse> getWordpressPostTags()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWordpressPostTags(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WordPressTagsResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getWordpressSites**
> Array<WordPressSiteResponse> getWordpressSites()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWordpressSites(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WordPressSiteResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **integrationAuthorize**
> any integrationAuthorize()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let state: string; // (default to undefined)

const { status, data } = await apiInstance.integrationAuthorize(
    slug,
    state
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | **IntegrationSlug** |  | defaults to undefined|
| **state** | [**string**] |  | defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **integrationCallback**
> any integrationCallback()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)

const { status, data } = await apiInstance.integrationCallback(
    slug
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | **IntegrationSlug** |  | defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listJiraWebhooks**
> JiraWebhooksResponse listJiraWebhooks()

List all registered Jira webhooks for the workspace\'s Atlassian integration.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listJiraWebhooks(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**JiraWebhooksResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listProductFruitsKbCategories**
> Array<ProductFruitsKBCategoryResponse> listProductFruitsKbCategories()

List the workspace\'s Product Fruits knowledge base categories.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listProductFruitsKbCategories(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ProductFruitsKBCategoryResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listProductFruitsKbLanguages**
> ProductFruitsKBLanguagesResponse listProductFruitsKbLanguages()

List the language codes the workspace\'s knowledge base publishes in.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listProductFruitsKbLanguages(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProductFruitsKBLanguagesResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listZendeskKbCategories**
> Array<ZendeskKBCategoryResponse> listZendeskKbCategories()

List the workspace\'s Zendesk knowledge base categories.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)
let locale: string; //Locale filter (e.g. en-us) (optional) (default to undefined)

const { status, data } = await apiInstance.listZendeskKbCategories(
    workspaceId,
    locale
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **locale** | [**string**] | Locale filter (e.g. en-us) | (optional) defaults to undefined|


### Return type

**Array<ZendeskKBCategoryResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listZendeskKbLabels**
> Array<ZendeskKBLabelResponse> listZendeskKbLabels()

List the labels the workspace\'s Zendesk knowledge base articles use.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listZendeskKbLabels(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ZendeskKBLabelResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listZendeskKbLocales**
> ZendeskKBLocalesResponse listZendeskKbLocales()

List the locales the workspace\'s Zendesk knowledge base publishes in.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listZendeskKbLocales(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ZendeskKBLocalesResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listZendeskKbSections**
> Array<ZendeskKBSectionResponse> listZendeskKbSections()

List the workspace\'s Zendesk knowledge base sections.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)
let categoryId: number; //Category ID to filter sections (optional) (default to undefined)

const { status, data } = await apiInstance.listZendeskKbSections(
    workspaceId,
    categoryId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **categoryId** | [**number**] | Category ID to filter sections | (optional) defaults to undefined|


### Return type

**Array<ZendeskKBSectionResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **messagingWebhook**
> any messagingWebhook()

Zendesk Sunshine Conversations (Messaging API) webhook endpoint.  Receives webhook events from the Sunshine Conversations API: - conversation:message -- agent replies to escalated conversations - switchboard:passControl -- control handed back to our bot - switchboard:releaseControl -- agent releases control  Agent messages are routed back to the originating FlowHunt session via the ZendeskAgentReply trigger.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

const { status, data } = await apiInstance.messagingWebhook();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **messagingWebhookHead**
> any messagingWebhookHead()

Health check endpoint for Zendesk webhook registration.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

const { status, data } = await apiInstance.messagingWebhookHead();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **resolveIntegrationGatewayToken**
> IntegrationGatewayResponse resolveIntegrationGatewayToken()

Resolves a temporary token issued by an AI agent when a required integration is missing.  Returns the workspace and slug so the frontend can redirect to the integration setup page.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let token: string; // (default to undefined)

const { status, data } = await apiInstance.resolveIntegrationGatewayToken(
    token
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] |  | defaults to undefined|


### Return type

**IntegrationGatewayResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchIntegrations**
> Array<IntegrationDetailResponse> searchIntegrations(integrationSearchRequest)


### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    IntegrationSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let slug: IntegrationSlug; // (default to undefined)
let workspaceId: string; // (default to undefined)
let integrationSearchRequest: IntegrationSearchRequest; //

const { status, data } = await apiInstance.searchIntegrations(
    slug,
    workspaceId,
    integrationSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationSearchRequest** | **IntegrationSearchRequest**|  | |
| **slug** | **IntegrationSlug** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<IntegrationDetailResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **shopRedact**
> any shopRedact(shopRedactPayload)

Handle a ``shop/redact`` webhook from Shopify.  Sent 48 hours after a store owner uninstalls the app.

### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    ShopRedactPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let shopRedactPayload: ShopRedactPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.shopRedact(
    shopRedactPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **shopRedactPayload** | **ShopRedactPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAdminConsent**
> IntegrationDetailResponse updateAdminConsent()


### Example

```typescript
import {
    IntegrationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)
let integrationId: string; // (default to undefined)

const { status, data } = await apiInstance.updateAdminConsent(
    workspaceId,
    integrationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **integrationId** | [**string**] |  | defaults to undefined|


### Return type

**IntegrationDetailResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateAllowedDirectories**
> GoogleAllowedDirectoriesResponse updateAllowedDirectories(googleAllowedDirectoriesRequest)


### Example

```typescript
import {
    IntegrationsApi,
    Configuration,
    GoogleAllowedDirectoriesRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new IntegrationsApi(configuration);

let workspaceId: string; // (default to undefined)
let googleAllowedDirectoriesRequest: GoogleAllowedDirectoriesRequest; //

const { status, data } = await apiInstance.updateAllowedDirectories(
    workspaceId,
    googleAllowedDirectoriesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **googleAllowedDirectoriesRequest** | **GoogleAllowedDirectoriesRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**GoogleAllowedDirectoriesResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

