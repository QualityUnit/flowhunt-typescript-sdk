# V3Api

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelFlowSessionV3**](#cancelflowsessionv3) | **POST** /v3/flows/sessions/cancel | Cancel Flow Session V3|
|[**checkMigrationReadiness**](#checkmigrationreadiness) | **GET** /v3/flows/{flow_id}/migration-readiness | Check Migration Readiness|
|[**createChatbotSessionV3**](#createchatbotsessionv3) | **POST** /v3/flows/sessions/create | Create Chatbot Session V3|
|[**createFlowSessionV3**](#createflowsessionv3) | **POST** /v3/flows/sessions/from_flow/create | Create Flow Session V3|
|[**createMessageFeedbackV3**](#createmessagefeedbackv3) | **POST** /v3/flows/sessions/feedback | Create Message Feedback V3|
|[**createV3FlowAssistantSession**](#createv3flowassistantsession) | **POST** /v3/flow-assistants/create | Create V3 Flow Assistant Session|
|[**deleteAttachmentV3**](#deleteattachmentv3) | **DELETE** /v3/flows/sessions/attachments/{file_id} | Delete Attachment V3|
|[**fireChatHookV3**](#firechathookv3) | **POST** /v3/flows/sessions/hook | Fire Chat Hook V3|
|[**fireSessionClosed**](#firesessionclosed) | **POST** /v3/flows/{flow_id}/sessions/{session_id}/fire-session-closed | Fire Session Closed|
|[**getAllComponentsV3**](#getallcomponentsv3) | **GET** /v3/flows/components/all | Get All Components V3|
|[**getArtefactContentV3**](#getartefactcontentv3) | **GET** /v3/flows/sessions/artefacts/{artefact_id} | Get artefact content|
|[**getAttachmentsV3**](#getattachmentsv3) | **GET** /v3/flows/sessions/attachments | Get Attachments V3|
|[**getTool**](#gettool) | **GET** /v3/tools/{step_name} | Get Tool|
|[**getV3Components**](#getv3components) | **GET** /v3/flows/components/v3 | Get V3 Components|
|[**goBackV3**](#gobackv3) | **POST** /v3/flows/sessions/back | Go Back V3|
|[**invokeFlowResponseV3**](#invokeflowresponsev3) | **POST** /v3/flows/sessions/invoke | Invoke Flow Response V3|
|[**invokeSearchV3**](#invokesearchv3) | **POST** /v3/flows/sessions/search | Invoke Search V3|
|[**invokeV3FlowAssistantResponse**](#invokev3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invoke | Invoke V3 Flow Assistant Response|
|[**listTools**](#listtools) | **GET** /v3/tools | List Tools|
|[**migrateFlowToV3**](#migrateflowtov3) | **POST** /v3/flows/{flow_id}/migrate-to-v3 | Migrate Flow To V3|
|[**pollFlowResponseV3**](#pollflowresponsev3) | **POST** /v3/flows/sessions/invocation_response/{from_timestamp} | Poll Flow Response V3|
|[**pollUiElementAssistant**](#polluielementassistant) | **POST** /v3/flow-assistants/ui-element/{session_id}/events/{from_timestamp} | Poll Ui Element Assistant|
|[**pollV3FlowAssistantResponse**](#pollv3flowassistantresponse) | **POST** /v3/flow-assistants/{session_id}/invocation_response/{from_timestamp} | Poll V3 Flow Assistant Response|
|[**resumeHookV3**](#resumehookv3) | **POST** /v3/flows/sessions/resume-hook | Resume Hook V3|
|[**startUiElementAssistant**](#startuielementassistant) | **POST** /v3/flow-assistants/ui-element | Start Ui Element Assistant|
|[**updateSessionVariablesV3**](#updatesessionvariablesv3) | **PATCH** /v3/flows/sessions/variables | Update Session Variables V3|
|[**uploadAttachmentsV3**](#uploadattachmentsv3) | **POST** /v3/flows/sessions/attachments | Upload Attachments V3|
|[**validateComponent**](#validatecomponent) | **POST** /v3/flows/components/{component_id}/validate | Validate Component|
|[**validateFlow**](#validateflow) | **POST** /v3/flows/validate | Validate Flow|

# **cancelFlowSessionV3**
> Completed cancelFlowSessionV3()

Cancel the in-flight flow session resolved from the session-id header.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **checkMigrationReadiness**
> { [key: string]: any; } checkMigrationReadiness()

Check if a flow is ready to be migrated to v3.  Returns information about: - Whether the flow can be migrated - Current engine version - Incompatible components (if any) - List of available v3 components  Args:     workspace_id: The workspace ID     flow_id: The flow ID to check     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict with migration readiness information

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.checkMigrationReadiness(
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

**{ [key: string]: any; }**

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
    V3Api,
    Configuration,
    FlowSessionCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **createFlowSessionV3**
> FlowSessionResponse createFlowSessionV3(flowSessionCreateFromFlowRequest)

Create an authenticated flow session, scoped to the caller\'s workspace.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionCreateFromFlowRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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
    V3Api,
    Configuration,
    FlowMessageFeedbackRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **createV3FlowAssistantSession**
> FlowSessionResponse createV3FlowAssistantSession(flowAssistantSessionCreateRequest)

Create a new assistant session.  Returns session_id and created_at for the new session.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowAssistantSessionCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let workspaceId: string; // (default to undefined)
let flowAssistantSessionCreateRequest: FlowAssistantSessionCreateRequest; //

const { status, data } = await apiInstance.createV3FlowAssistantSession(
    workspaceId,
    flowAssistantSessionCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowAssistantSessionCreateRequest** | **FlowAssistantSessionCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteAttachmentV3**
> Completed deleteAttachmentV3()

Delete an attachment from the session.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **fireChatHookV3**
> FlowSessionInvocationResponse fireChatHookV3(flowSessionHookRequest)

Fire a chat hook for the session (rate-limited per session).

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionHookRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **fireSessionClosed**
> ManualSessionClosedResponse fireSessionClosed()

Manually fire the SessionClosed trigger for a live session.  Used from the flow-editor playground so authors can iterate on their close-session branch without waiting ~3h for the natural idle timer.  Behaviour: - Loads the DRAFT branch of the flow (the version being authored). - Validates the flow contains a SessionClosed trigger node. - Validates the session exists in Redis and belongs to the workspace. - Rejects (409) when the session is already suppressed/escalated. - Rejects (400) with the engine\'s own reason when the close cannot   start (an invalid DRAFT graph, or a workflow that fails to start),   and leaves the session unsuppressed so a re-fire is not a false 409. - Revokes the pending Celery close-session task. - Marks the session ``session_close_suppressed`` so the scheduled task   cannot fire after this manual run. - Synchronously starts the close-session execution; the actual branch   output streams via the regular session event channel.  Args:     workspace_id: The workspace ID.     flow_id: The flow whose SessionClosed branch should fire.     session_id: The live session id to close.     flow_v3_controller: Injected controller.     user: Current authenticated user (must have UPDATE permission on         the workspace).  Returns:     ManualSessionClosedResponse with run_id and pending status.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let flowId: string; // (default to undefined)
let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.fireSessionClosed(
    flowId,
    sessionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ManualSessionClosedResponse**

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

# **getAllComponentsV3**
> { [key: string]: any; } getAllComponentsV3()

Get all v3 components with full metadata, organized by category.  Returns V2-compatible component structure with rich metadata including: - display_name, description, icon - Parameter definitions with types, defaults, UI field types - Output field definitions - Category organization  This endpoint is compatible with the v2 flow editor UI.  Args:     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict mapping category names to component definitions.     Example: {\"inputs\": {\"ChatInput\": {...}}, \"llms\": {\"OpenAILLM\": {...}}}

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

const { status, data } = await apiInstance.getAllComponentsV3();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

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

# **getArtefactContentV3**
> FlowSessionArtefactContentResponse getArtefactContentV3()

Retrieve the content of a specific artefact file created by Deep Agent

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **getTool**
> V3ToolResponse getTool()

Get a specific tool with full parameter details.  Returns detailed information about a tool including all parameters that can be configured or locked.  Args:     workspace_id: The workspace ID     step_name: The step name to retrieve     tools_controller: Injected controller     user: Current authenticated user  Returns:     V3ToolResponse with full tool details  Raises:     404: If tool not found

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let stepName: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getTool(
    stepName,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **stepName** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**V3ToolResponse**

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

# **getV3Components**
> { [key: string]: any; } getV3Components()

Get list of v3-compatible components.  Args:     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     Dict with list of registered v3 components and count

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

const { status, data } = await apiInstance.getV3Components();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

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

# **goBackV3**
> Completed goBackV3()

Return the chat to the Conversation Anchor before the current one.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionBackRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **invokeFlowResponseV3**
> FlowSessionInvocationResponse invokeFlowResponseV3(flowSessionInvokeRequest)

Invoke the flow with a new user message and return the invocation task.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionInvokeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **invokeSearchV3**
> FlowSessionInvocationResponse invokeSearchV3(flowSessionSearchRequest)

Run the flow from its Search On Type trigger with the typed phrase.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **invokeV3FlowAssistantResponse**
> FlowSessionInvocationResponse invokeV3FlowAssistantResponse(flowAssistantInvokeRequest)

Start an assistant invocation.  Returns immediately - client polls for events via invocation_response endpoint.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowAssistantInvokeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let sessionId: string; // (default to undefined)
let flowAssistantInvokeRequest: FlowAssistantInvokeRequest; //

const { status, data } = await apiInstance.invokeV3FlowAssistantResponse(
    sessionId,
    flowAssistantInvokeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowAssistantInvokeRequest** | **FlowAssistantInvokeRequest**|  | |
| **sessionId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionInvocationResponse**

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

# **listTools**
> V3ToolListResponse listTools()

List all available V3 tools.  Returns a list of tools that can be used with AI Agents. Supports optional search and category filtering.  Args:     workspace_id: The workspace ID     search: Optional search query     category: Optional category filter     tools_controller: Injected controller     user: Current authenticated user  Returns:     V3ToolListResponse with list of available tools

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let workspaceId: string; // (default to undefined)
let search: string; //Search query for tool name, description, or category (optional) (default to undefined)
let category: string; //Filter by category (optional) (default to undefined)

const { status, data } = await apiInstance.listTools(
    workspaceId,
    search,
    category
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **search** | [**string**] | Search query for tool name, description, or category | (optional) defaults to undefined|
| **category** | [**string**] | Filter by category | (optional) defaults to undefined|


### Return type

**V3ToolListResponse**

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

# **migrateFlowToV3**
> FlowDetailResponse migrateFlowToV3()

Migrate a v2 flow to v3 engine.  This endpoint: 1. Validates that all components in the flow are v3-compatible 2. Creates a new draft version of the flow with engine_version=\'v3\' 3. Returns the migrated flow details  Args:     workspace_id: The workspace ID     flow_id: The flow ID to migrate     force: If True, skip compatibility check (dangerous!)     remove_incompatible: If True, remove incompatible components instead of failing     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     FlowDetailResponse with the migrated flow

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let flowId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let force: boolean; //Skip compatibility check if True (optional) (default to false)
let removeIncompatible: boolean; //Remove incompatible components instead of failing (optional) (default to false)

const { status, data } = await apiInstance.migrateFlowToV3(
    flowId,
    workspaceId,
    force,
    removeIncompatible
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **force** | [**boolean**] | Skip compatibility check if True | (optional) defaults to false|
| **removeIncompatible** | [**boolean**] | Remove incompatible components instead of failing | (optional) defaults to false|


### Return type

**FlowDetailResponse**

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

# **pollFlowResponseV3**
> Array<FlowSessionEvent> pollFlowResponseV3()

Poll for flow invocation events produced since ``from_timestamp``.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **pollUiElementAssistant**
> Array<FlowSessionEvent> pollUiElementAssistant()

Poll the UI element assistant\'s events after the given timestamp.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let sessionId: string; // (default to undefined)
let fromTimestamp: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.pollUiElementAssistant(
    sessionId,
    fromTimestamp,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
| **fromTimestamp** | [**number**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowSessionEvent>**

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

# **pollV3FlowAssistantResponse**
> Array<FlowSessionEvent> pollV3FlowAssistantResponse()

Poll for events after the given timestamp.  Used by client to receive streamed responses from the assistant.

### Example

```typescript
import {
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let sessionId: string; // (default to undefined)
let fromTimestamp: number; // (default to undefined)

const { status, data } = await apiInstance.pollV3FlowAssistantResponse(
    sessionId,
    fromTimestamp
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
| **fromTimestamp** | [**number**] |  | defaults to undefined|


### Return type

**Array<FlowSessionEvent>**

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

# **resumeHookV3**
> Completed resumeHookV3(flowSessionResumeHookRequest)

Resume a paused flow session from a human-in-the-loop hook.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionResumeHookRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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

# **startUiElementAssistant**
> FlowSessionResponse startUiElementAssistant(uiElementAssistantRequest)

Start writing a UI Element step\'s element from a description.  Returns immediately - client polls the events endpoint for the element.

### Example

```typescript
import {
    V3Api,
    Configuration,
    UiElementAssistantRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let workspaceId: string; // (default to undefined)
let uiElementAssistantRequest: UiElementAssistantRequest; //

const { status, data } = await apiInstance.startUiElementAssistant(
    workspaceId,
    uiElementAssistantRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **uiElementAssistantRequest** | **UiElementAssistantRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateSessionVariablesV3**
> FlowSessionVariablesResponse updateSessionVariablesV3(flowSessionVariablesRequest)

Update the session\'s flow variables.

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowSessionVariablesRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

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
    V3Api,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let xFhSessionId: string; // (default to undefined)
let file: string; // (default to undefined)

const { status, data } = await apiInstance.uploadAttachmentsV3(
    xFhSessionId,
    file
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **xFhSessionId** | [**string**] |  | defaults to undefined|
| **file** | [**string**] |  | defaults to undefined|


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

# **validateComponent**
> ComponentValidationResponse validateComponent(componentValidateRequest)

Validate a V3 component configuration.  Validates that all required parameters have values and performs any component-specific validation rules.  Args:     component_id: The component type to validate (e.g., \"OpenAILLM\")     request: Request body with template values     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     ComponentValidationResponse with is_valid flag and error list

### Example

```typescript
import {
    V3Api,
    Configuration,
    ComponentValidateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let componentId: string; // (default to undefined)
let componentValidateRequest: ComponentValidateRequest; //

const { status, data } = await apiInstance.validateComponent(
    componentId,
    componentValidateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **componentValidateRequest** | **ComponentValidateRequest**|  | |
| **componentId** | [**string**] |  | defaults to undefined|


### Return type

**ComponentValidationResponse**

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

# **validateFlow**
> FlowValidationResponse validateFlow(flowValidateRequest)

Validate an entire V3 flow before publishing.  Validates all nodes in the flow, checking that required parameters have values and all component configurations are valid.  Args:     request: Request body with list of nodes to validate     flow_v3_controller: Injected controller     user: Current authenticated user  Returns:     FlowValidationResponse with is_valid flag and list of errors     including node_id and component_type for each error

### Example

```typescript
import {
    V3Api,
    Configuration,
    FlowValidateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new V3Api(configuration);

let flowValidateRequest: FlowValidateRequest; //

const { status, data } = await apiInstance.validateFlow(
    flowValidateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowValidateRequest** | **FlowValidateRequest**|  | |


### Return type

**FlowValidationResponse**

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

