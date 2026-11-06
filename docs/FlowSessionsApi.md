# FlowSessionsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**applyImprovedPrompt**](#applyimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/apply | Apply Improved Prompt|
|[**deleteChatbotSessionView**](#deletechatbotsessionview) | **DELETE** /v2/chatbots/sessions/{session_id} | Delete Chatbot Session View|
|[**getChartFeedback**](#getchartfeedback) | **POST** /v2/chatbots/sessions/charts | Get Chart Feedback|
|[**getChartSessionDuration**](#getchartsessionduration) | **POST** /v2/chatbots/sessions/chart_session_duration | Get Chart Session Duration|
|[**getChatbotSessionView**](#getchatbotsessionview) | **GET** /v2/chatbots/sessions/{session_id} | Get Chatbot Session View|
|[**getChatbotSessionsCsvExportStatus**](#getchatbotsessionscsvexportstatus) | **GET** /v2/chatbots/sessions/search/export-csv/{task_id} | Get Chatbot Sessions Csv Export Status|
|[**getToolCallsChartFeedback**](#gettoolcallschartfeedback) | **POST** /v2/chatbots/sessions/chart_tool_calls | Get Tool Calls Chart Feedback|
|[**improvePromptFromHistory**](#improvepromptfromhistory) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt | Improve Prompt From History|
|[**pollImprovedPrompt**](#pollimprovedprompt) | **POST** /v2/chatbots/sessions/{session_id}/improve_prompt/status | Poll Improved Prompt|
|[**searchChatbotSessionsView**](#searchchatbotsessionsview) | **POST** /v2/chatbots/sessions/search | Search Chatbot Sessions View|
|[**searchFlowEvent**](#searchflowevent) | **POST** /v2/chatbots/sessions/search_event | Search Flow Event|
|[**startChatbotSessionsCsvExport**](#startchatbotsessionscsvexport) | **POST** /v2/chatbots/sessions/search/export-csv | Start Chatbot Sessions Csv Export|
|[**updateChatbotSessionView**](#updatechatbotsessionview) | **PUT** /v2/chatbots/sessions/{session_id} | Update Chatbot Session View|

# **applyImprovedPrompt**
> Completed applyImprovedPrompt(applyImprovedPromptRequest)

Write a reviewed system prompt and publish the AI Studio flow.  For an AI Studio agent this updates the selected prompt in the saved draft, then publishes that whole draft before returning success. Agent-team projects have no draft/publish concept, so an AI Projects agent is refused (400) rather than written live.

### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    ApplyImprovedPromptRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let applyImprovedPromptRequest: ApplyImprovedPromptRequest; //

const { status, data } = await apiInstance.applyImprovedPrompt(
    sessionId,
    workspaceId,
    applyImprovedPromptRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **applyImprovedPromptRequest** | **ApplyImprovedPromptRequest**|  | |
| **sessionId** | [**string**] |  | defaults to undefined|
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

# **deleteChatbotSessionView**
> Completed deleteChatbotSessionView()


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteChatbotSessionView(
    sessionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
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

# **getChartFeedback**
> FeedbackChartResponse getChartFeedback(sessionChartsRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    SessionChartsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let sessionChartsRequest: SessionChartsRequest; //

const { status, data } = await apiInstance.getChartFeedback(
    workspaceId,
    sessionChartsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionChartsRequest** | **SessionChartsRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FeedbackChartResponse**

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

# **getChartSessionDuration**
> ChartSessionDurationResponse getChartSessionDuration(sessionChartsRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    SessionChartsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let sessionChartsRequest: SessionChartsRequest; //

const { status, data } = await apiInstance.getChartSessionDuration(
    workspaceId,
    sessionChartsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionChartsRequest** | **SessionChartsRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ChartSessionDurationResponse**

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

# **getChatbotSessionView**
> FlowSessionViewResponse getChatbotSessionView()


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getChatbotSessionView(
    sessionId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionViewResponse**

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

# **getChatbotSessionsCsvExportStatus**
> TaskResponse getChatbotSessionsCsvExportStatus()

Poll an async chatbot-history CSV export.  On SUCCESS the ``result`` field carries a presigned URL to the CSV.

### Example

```typescript
import {
    FlowSessionsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let taskId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getChatbotSessionsCsvExportStatus(
    taskId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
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

# **getToolCallsChartFeedback**
> Array<ToolCallFeedbackResponse> getToolCallsChartFeedback(chartsFeedbackRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    ChartsFeedbackRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let chartsFeedbackRequest: ChartsFeedbackRequest; //

const { status, data } = await apiInstance.getToolCallsChartFeedback(
    workspaceId,
    chartsFeedbackRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **chartsFeedbackRequest** | **ChartsFeedbackRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ToolCallFeedbackResponse>**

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

# **improvePromptFromHistory**
> ImprovedPromptFromHistoryResponse improvePromptFromHistory(improvePromptFromHistoryRequest)

Suggest a system-prompt change for the agent that ran this session.  The transcript and the agent\'s current prompt are resolved server-side — the caller sends only its annotation.

### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    ImprovePromptFromHistoryRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let improvePromptFromHistoryRequest: ImprovePromptFromHistoryRequest; //

const { status, data } = await apiInstance.improvePromptFromHistory(
    sessionId,
    workspaceId,
    improvePromptFromHistoryRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **improvePromptFromHistoryRequest** | **ImprovePromptFromHistoryRequest**|  | |
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ImprovedPromptFromHistoryResponse**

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

# **pollImprovedPrompt**
> ImprovedPromptFromHistoryResponse pollImprovedPrompt(pollImprovedPromptRequest)

Poll a rewrite started by ``improve_prompt``.  Returns PENDING while the suggester flow runs, then the parsed suggestion (SUCCESS) or no suggestion (FAILED). The suggester is never waited on inside a request — this is polled on a timer instead.

### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    PollImprovedPromptRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let pollImprovedPromptRequest: PollImprovedPromptRequest; //

const { status, data } = await apiInstance.pollImprovedPrompt(
    sessionId,
    workspaceId,
    pollImprovedPromptRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **pollImprovedPromptRequest** | **PollImprovedPromptRequest**|  | |
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ImprovedPromptFromHistoryResponse**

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

# **searchChatbotSessionsView**
> Array<FlowSessionViewResponse> searchChatbotSessionsView(flowSessionViewSearchRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    FlowSessionViewSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowSessionViewSearchRequest: FlowSessionViewSearchRequest; //

const { status, data } = await apiInstance.searchChatbotSessionsView(
    workspaceId,
    flowSessionViewSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionViewSearchRequest** | **FlowSessionViewSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowSessionViewResponse>**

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

# **searchFlowEvent**
> Array<FlowEventsSearchResponse> searchFlowEvent(flowEventsSearchRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    FlowEventsSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowEventsSearchRequest: FlowEventsSearchRequest; //

const { status, data } = await apiInstance.searchFlowEvent(
    workspaceId,
    flowEventsSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowEventsSearchRequest** | **FlowEventsSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<FlowEventsSearchResponse>**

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

# **startChatbotSessionsCsvExport**
> TaskResponse startChatbotSessionsCsvExport(flowSessionViewExportRequest)

Start an async CSV export of the current chatbot session view scope.  Returns a task id; poll ``GET /search/export-csv/{task_id}`` for the presigned download URL.

### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    FlowSessionViewExportRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let workspaceId: string; // (default to undefined)
let flowSessionViewExportRequest: FlowSessionViewExportRequest; //

const { status, data } = await apiInstance.startChatbotSessionsCsvExport(
    workspaceId,
    flowSessionViewExportRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionViewExportRequest** | **FlowSessionViewExportRequest**|  | |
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

# **updateChatbotSessionView**
> FlowSessionViewResponse updateChatbotSessionView(flowSessionViewUpdateRequest)


### Example

```typescript
import {
    FlowSessionsApi,
    Configuration,
    FlowSessionViewUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new FlowSessionsApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let flowSessionViewUpdateRequest: FlowSessionViewUpdateRequest; //

const { status, data } = await apiInstance.updateChatbotSessionView(
    sessionId,
    workspaceId,
    flowSessionViewUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **flowSessionViewUpdateRequest** | **FlowSessionViewUpdateRequest**|  | |
| **sessionId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**FlowSessionViewResponse**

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

