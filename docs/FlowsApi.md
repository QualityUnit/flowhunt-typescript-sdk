# FlowsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkDeleteFlows**](#bulkdeleteflows) | **POST** /v2/flows/delete | Bulk Delete Flows|
|[**bulkUpdateFlows**](#bulkupdateflows) | **POST** /v2/flows/update | Bulk Update Flows|
|[**cancelFlowSessionV3**](#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3|
|[**createChatbotSessionV3**](#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3|
|[**createFlow**](#createflow) | **POST** /v2/flows/create | Create Flow|
|[**createFlowCategory**](#createflowcategory) | **POST** /v2/flows/categories/create | Create Flow Category|
|[**createFlowCron**](#createflowcron) | **POST** /v2/flows/crons/create | Create Flow Cron|
|[**createFlowSessionV3**](#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3|
|[**createMessageFeedbackV3**](#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3|
|[**deleteAttachmentV3**](#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3|
|[**deleteFlow**](#deleteflow) | **DELETE** /v2/flows/{flow_id} | Delete Flow|
|[**deleteFlowCategory**](#deleteflowcategory) | **DELETE** /v2/flows/categories/{cat_id} | Delete Flow Category|
|[**deleteFlowCron**](#deleteflowcron) | **DELETE** /v2/flows/crons/{flow_id}/{cron_id} | Delete Flow Cron|
|[**downloadAttachment**](#downloadattachment) | **GET** /v2/flows/sessions/{session_id}/attachments/{file_id} | Download attachment|
|[**executeFlowCron**](#executeflowcron) | **POST** /v2/flows/crons/{flow_id}/{cron_id}/execute | Execute Flow Cron|
|[**fireChatHookV3**](#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3|
|[**generateCommitMessage**](#generatecommitmessage) | **POST** /v2/flows/{flow_id}/generate-commit-msg | Generate Commit Message|
|[**get**](#get) | **GET** /v2/flows/{flow_id} | Get|
|[**getArtefactContentV3**](#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content|
|[**getAttachmentsV3**](#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3|
|[**getFlowVersionPromptChanges**](#getflowversionpromptchanges) | **GET** /v2/flows/{flow_id}/version_history/{version_nr}/prompt_changes | Get Flow Version Prompt Changes|
|[**getFlowVersions**](#getflowversions) | **GET** /v2/flows/{flow_id}/version_history | Get Flow Versions|
|[**getInvokedFlowResults**](#getinvokedflowresults) | **GET** /v2/flows/{flow_id}/{task_id} | Get Invoked Flow Results|
|[**getPublicFlow**](#getpublicflow) | **GET** /v2/flows/public/{flow_id} | Get Public Flow|
|[**getTriggerTypes**](#gettriggertypes) | **POST** /v2/flows/{flow_id}/triggers | Get Trigger Types|
|[**goBackV3**](#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3|
|[**invokeFlow**](#invokeflow) | **POST** /v2/flows/{flow_id}/invoke | Invoke Flow|
|[**invokeFlowResponseV3**](#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3|
|[**invokeFlowSingleton**](#invokeflowsingleton) | **POST** /v2/flows/{flow_id}/invoke_singleton | Invoke Flow Singleton|
|[**invokeFlowSync**](#invokeflowsync) | **POST** /v2/flows/{flow_id}/invoke_sync | Invoke Flow Sync|
|[**invokeSearchV3**](#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3|
|[**pollFlowResponseV3**](#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3|
|[**publishFlow**](#publishflow) | **POST** /v2/flows/{flow_id}/publish | Publish Flow|
|[**restoreFlowVersion**](#restoreflowversion) | **POST** /v2/flows/{flow_id}/version_history/{branch}/restore | Restore Flow Version|
|[**resumeHookV3**](#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3|
|[**search**](#search) | **POST** /v2/flows/ | Search|
|[**searchAll**](#searchall) | **POST** /v2/flows/all | Search All|
|[**searchFlowCategories**](#searchflowcategories) | **POST** /v2/flows/categories/search | Search Flow Categories|
|[**searchFlowCrons**](#searchflowcrons) | **POST** /v2/flows/crons/search | Search Flow Crons|
|[**updateFlow**](#updateflow) | **PUT** /v2/flows/{flow_id} | Update Flow|
|[**updateFlowCategory**](#updateflowcategory) | **PUT** /v2/flows/categories/{cat_id} | Update Flow Category|
|[**updateFlowCron**](#updateflowcron) | **PUT** /v2/flows/crons/{flow_id}/{cron_id} | Update Flow Cron|
|[**updateSessionVariablesV3**](#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3|
|[**uploadAttachmentsV3**](#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3|

# **bulkDeleteFlows**
> Completed bulkDeleteFlows(flowBulkDeleteRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowBulkDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowBulkDeleteRequest: FlowBulkDeleteRequest; //

const { status, data } = await apiInstance.bulkDeleteFlows(
    workspaceId,
    flowBulkDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowBulkDeleteRequest** | **FlowBulkDeleteRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **bulkUpdateFlows**
> Completed bulkUpdateFlows(flowBulkUpdateRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowBulkUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowBulkUpdateRequest: FlowBulkUpdateRequest; //

const { status, data } = await apiInstance.bulkUpdateFlows(
    workspaceId,
    flowBulkUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowBulkUpdateRequest** | **FlowBulkUpdateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **cancelFlowSessionV3**
> Completed cancelFlowSessionV3()

Cancel the in-flight flow session resolved from the session-id header.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelFlowSessionV3(
    xFhSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **createChatbotSessionV3**
> FlowSessionResponse createChatbotSessionV3(flowSessionCreateRequest)

Create an anonymous chatbot session.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowSessionCreateRequest: FlowSessionCreateRequest; //

const { status, data } = await apiInstance.createChatbotSessionV3(
    workspaceId,
    flowSessionCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionCreateRequest** | **FlowSessionCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createFlow**
> FlowDetailResponse createFlow(flowCreate)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCreate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowCreate: FlowCreate; //

const { status, data } = await apiInstance.createFlow(
    workspaceId,
    flowCreate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCreate** | **FlowCreate**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowDetailResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createFlowCategory**
> FlowCategoryResponse createFlowCategory(flowCategoryCreateRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCategoryCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowCategoryCreateRequest: FlowCategoryCreateRequest; //

const { status, data } = await apiInstance.createFlowCategory(
    workspaceId,
    flowCategoryCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCategoryCreateRequest** | **FlowCategoryCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowCategoryResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createFlowCron**
> FlowCronResponse createFlowCron(flowCronCreateRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCronCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowCronCreateRequest: FlowCronCreateRequest; //

const { status, data } = await apiInstance.createFlowCron(
    workspaceId,
    flowCronCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCronCreateRequest** | **FlowCronCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowCronResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createFlowSessionV3**
> FlowSessionResponse createFlowSessionV3(flowSessionCreateFromFlowRequest)

Create an authenticated flow session, scoped to the caller\'s workspace.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionCreateFromFlowRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowSessionCreateFromFlowRequest: FlowSessionCreateFromFlowRequest; //

const { status, data } = await apiInstance.createFlowSessionV3(
    workspaceId,
    flowSessionCreateFromFlowRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionCreateFromFlowRequest** | **FlowSessionCreateFromFlowRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **createMessageFeedbackV3**
> FlowMessageFeedbackResponse createMessageFeedbackV3(flowMessageFeedbackRequest)

Record thumbs-up/down feedback for a session message.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowMessageFeedbackRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowMessageFeedbackRequest: FlowMessageFeedbackRequest; //

const { status, data } = await apiInstance.createMessageFeedbackV3(
    xFhSessionId,
    flowMessageFeedbackRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowMessageFeedbackRequest** | **FlowMessageFeedbackRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowMessageFeedbackResponse**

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

# **deleteAttachmentV3**
> Completed deleteAttachmentV3()

Delete an attachment from the session.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let fileId: string; // (default to undefined)
let xFhSessionId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAttachmentV3(
    fileId,
    xFhSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **fileId** | [**string**] |  | defaults to undefined|
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **deleteFlow**
> Completed deleteFlow()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteFlow(
    flowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **deleteFlowCategory**
> Completed deleteFlowCategory()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let catId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteFlowCategory(
    catId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **catId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **deleteFlowCron**
> Completed deleteFlowCron()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let cronId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteFlowCron(
    flowId,
    cronId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **cronId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **downloadAttachment**
> any downloadAttachment()

Download a specific attachment file from the session

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let sessionId: string; // (default to undefined)
let fileId: string; // (default to undefined)

const { status, data } = await apiInstance.downloadAttachment(
    sessionId,
    fileId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
| **fileId** | [**string**] |  | defaults to undefined|


### Return type

**any**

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

# **executeFlowCron**
> TaskResponse executeFlowCron()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let cronId: string; // (default to undefined)
let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.executeFlowCron(
    cronId,
    flowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cronId** | [**string**] |  | defaults to undefined|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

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

# **fireChatHookV3**
> FlowSessionInvocationResponse fireChatHookV3(flowSessionHookRequest)

Fire a chat hook for the session (rate-limited per session).

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionHookRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionHookRequest: FlowSessionHookRequest; //

const { status, data } = await apiInstance.fireChatHookV3(
    xFhSessionId,
    flowSessionHookRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionHookRequest** | **FlowSessionHookRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionInvocationResponse**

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

# **generateCommitMessage**
> FlowCommitResponse generateCommitMessage()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.generateCommitMessage(
    flowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowCommitResponse**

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

# **get**
> FlowDetailResponse get()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let branch: string; // (optional) (default to 'D')

const { status, data } = await apiInstance.get(
    flowId,
    workspaceId,
    branch
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **branch** | [**string**] |  | (optional) defaults to 'D'|


### Return type

**FlowDetailResponse**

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

# **getArtefactContentV3**
> FlowSessionArtefactContentResponse getArtefactContentV3()

Retrieve the content of a specific artefact file created by Deep Agent

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let artefactId: string; // (default to undefined)
let xFhSessionId: string; // (default to undefined)

const { status, data } = await apiInstance.getArtefactContentV3(
    artefactId,
    xFhSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **artefactId** | [**string**] |  | defaults to undefined|
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionArtefactContentResponse**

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

# **getAttachmentsV3**
> Array<InhouseAttachment> getAttachmentsV3()

List attachments uploaded to the session.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)

const { status, data } = await apiInstance.getAttachmentsV3(
    xFhSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Array<InhouseAttachment>**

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

# **getFlowVersionPromptChanges**
> FlowVersionPromptChangesResponse getFlowVersionPromptChanges()

Return the agent system prompts that changed in a flow version.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let versionNr: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getFlowVersionPromptChanges(
    flowId,
    versionNr,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **versionNr** | [**number**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowVersionPromptChangesResponse**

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

# **getFlowVersions**
> Array<FlowVersionHistoryResponse> getFlowVersions()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getFlowVersions(
    flowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowVersionHistoryResponse>**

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

# **getInvokedFlowResults**
> TaskResponse getInvokedFlowResults()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let taskId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getInvokedFlowResults(
    flowId,
    taskId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **taskId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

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

# **getPublicFlow**
> FlowDetailResponse getPublicFlow()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)

const { status, data } = await apiInstance.getPublicFlow(
    flowId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|


### Return type

**FlowDetailResponse**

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

# **getTriggerTypes**
> TriggerResponse getTriggerTypes()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getTriggerTypes(
    flowId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TriggerResponse**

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

# **goBackV3**
> Completed goBackV3()

Return the chat to the Conversation Anchor before the current one.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionBackRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionBackRequest: FlowSessionBackRequest; // (optional)

const { status, data } = await apiInstance.goBackV3(
    xFhSessionId,
    flowSessionBackRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionBackRequest** | **FlowSessionBackRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **invokeFlow**
> TaskResponse invokeFlow(flowInvokeRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowInvokeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowInvokeRequest: FlowInvokeRequest; //

const { status, data } = await apiInstance.invokeFlow(
    flowId,
    workspaceId,
    flowInvokeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowInvokeRequest** | **FlowInvokeRequest**|  | |
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invokeFlowResponseV3**
> FlowSessionInvocationResponse invokeFlowResponseV3(flowSessionInvokeRequest)

Invoke the flow with a new user message and return the invocation task.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionInvokeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionInvokeRequest: FlowSessionInvokeRequest; //

const { status, data } = await apiInstance.invokeFlowResponseV3(
    xFhSessionId,
    flowSessionInvokeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionInvokeRequest** | **FlowSessionInvokeRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionInvocationResponse**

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

# **invokeFlowSingleton**
> TaskResponse invokeFlowSingleton(flowInvokeRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowInvokeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowInvokeRequest: FlowInvokeRequest; //

const { status, data } = await apiInstance.invokeFlowSingleton(
    flowId,
    workspaceId,
    flowInvokeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowInvokeRequest** | **FlowInvokeRequest**|  | |
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invokeFlowSync**
> FlowInvokeResponse invokeFlowSync(flowInvokeSyncRequest)

Run the published flow and return its answer in the same response.  Waits up to `timeout_seconds` (1 to 120). A run that fails returns 200 with status ERROR; a run that does not finish in time is cancelled and returns 504.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowInvokeSyncRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowInvokeSyncRequest: FlowInvokeSyncRequest; //

const { status, data } = await apiInstance.invokeFlowSync(
    flowId,
    workspaceId,
    flowInvokeSyncRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowInvokeSyncRequest** | **FlowInvokeSyncRequest**|  | |
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowInvokeResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**504** | Gateway Timeout |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **invokeSearchV3**
> FlowSessionInvocationResponse invokeSearchV3(flowSessionSearchRequest)

Run the flow from its Search On Type trigger with the typed phrase.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionSearchRequest: FlowSessionSearchRequest; //

const { status, data } = await apiInstance.invokeSearchV3(
    xFhSessionId,
    flowSessionSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionSearchRequest** | **FlowSessionSearchRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionInvocationResponse**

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

# **pollFlowResponseV3**
> Array<FlowSessionEvent> pollFlowResponseV3()

Poll for flow invocation events produced since ``from_timestamp``.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let fromTimestamp: number; // (default to undefined)
let xFhSessionId: string; // (default to undefined)

const { status, data } = await apiInstance.pollFlowResponseV3(
    fromTimestamp,
    xFhSessionId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **fromTimestamp** | [**number**] |  | defaults to undefined|
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowSessionEvent>**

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

# **publishFlow**
> FlowDetailResponse publishFlow(flowCommitRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCommitRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowCommitRequest: FlowCommitRequest; //

const { status, data } = await apiInstance.publishFlow(
    flowId,
    workspaceId,
    flowCommitRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCommitRequest** | **FlowCommitRequest**|  | |
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowDetailResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **restoreFlowVersion**
> Completed restoreFlowVersion()


### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let branch: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.restoreFlowVersion(
    flowId,
    branch,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **branch** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **resumeHookV3**
> Completed resumeHookV3(flowSessionResumeHookRequest)

Resume a paused flow session from a human-in-the-loop hook.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionResumeHookRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionResumeHookRequest: FlowSessionResumeHookRequest; //

const { status, data } = await apiInstance.resumeHookV3(
    xFhSessionId,
    flowSessionResumeHookRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionResumeHookRequest** | **FlowSessionResumeHookRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **search**
> Array<FlowResponse> search(flowSearchRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowSearchRequest: FlowSearchRequest; //

const { status, data } = await apiInstance.search(
    workspaceId,
    flowSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSearchRequest** | **FlowSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchAll**
> Array<FlowResponse> searchAll(allFlowsSearchRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    AllFlowsSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let allFlowsSearchRequest: AllFlowsSearchRequest; //

const { status, data } = await apiInstance.searchAll(
    workspaceId,
    allFlowsSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **allFlowsSearchRequest** | **AllFlowsSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchFlowCategories**
> Array<FlowCategoryResponse> searchFlowCategories(flowCategorySearchRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCategorySearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowCategorySearchRequest: FlowCategorySearchRequest; //

const { status, data } = await apiInstance.searchFlowCategories(
    workspaceId,
    flowCategorySearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCategorySearchRequest** | **FlowCategorySearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowCategoryResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **searchFlowCrons**
> Array<FlowCronResponse> searchFlowCrons(flowCronSearchRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCronSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowCronSearchRequest: FlowCronSearchRequest; //

const { status, data } = await apiInstance.searchFlowCrons(
    workspaceId,
    flowCronSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCronSearchRequest** | **FlowCronSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowCronResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateFlow**
> FlowDetailResponse updateFlow(flowUpdate)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowUpdate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowUpdate: FlowUpdate; //

const { status, data } = await apiInstance.updateFlow(
    flowId,
    workspaceId,
    flowUpdate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowUpdate** | **FlowUpdate**|  | |
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowDetailResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateFlowCategory**
> FlowCategoryResponse updateFlowCategory(flowCategoryCreateRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCategoryCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let catId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowCategoryCreateRequest: FlowCategoryCreateRequest; //

const { status, data } = await apiInstance.updateFlowCategory(
    catId,
    workspaceId,
    flowCategoryCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCategoryCreateRequest** | **FlowCategoryCreateRequest**|  | |
| **catId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowCategoryResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateFlowCron**
> FlowCronResponse updateFlowCron(flowCronUpdateRequest)


### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowCronUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let cronId: string; // (default to undefined)
let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowCronUpdateRequest: FlowCronUpdateRequest; //

const { status, data } = await apiInstance.updateFlowCron(
    cronId,
    flowId,
    workspaceId,
    flowCronUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowCronUpdateRequest** | **FlowCronUpdateRequest**|  | |
| **cronId** | [**string**] |  | defaults to undefined|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowCronResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateSessionVariablesV3**
> FlowSessionVariablesResponse updateSessionVariablesV3(flowSessionVariablesRequest)

Update the session\'s flow variables.

### Example

```typescript
import {
    FlowsApi,
    Configuration,
    FlowSessionVariablesRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let flowSessionVariablesRequest: FlowSessionVariablesRequest; //

const { status, data } = await apiInstance.updateSessionVariablesV3(
    xFhSessionId,
    flowSessionVariablesRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionVariablesRequest** | **FlowSessionVariablesRequest**|  | |
| **xFhSessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionVariablesResponse**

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

# **uploadAttachmentsV3**
> InhouseAttachment uploadAttachmentsV3()

Upload an attachment to the session.

### Example

```typescript
import {
    FlowsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowsApi(configuration);

let xFhSessionId: string; // (default to undefined)
let file: File; // (default to undefined)

const { status, data } = await apiInstance.uploadAttachmentsV3(
    xFhSessionId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **xFhSessionId** | [**string**] |  | defaults to undefined|
| **file** | [**File**] |  | defaults to undefined|


### Return type

**InhouseAttachment**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

