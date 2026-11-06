# AmICitedScheduledPromptsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createScheduledPrompt**](#createscheduledprompt) | **POST** /v2/amicited/scheduled-prompts | Create Scheduled Prompt|
|[**deleteScheduledPrompt**](#deletescheduledprompt) | **DELETE** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Delete Scheduled Prompt|
|[**getScheduledPrompt**](#getscheduledprompt) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Get Scheduled Prompt|
|[**getScheduledPromptCalendar**](#getscheduledpromptcalendar) | **GET** /v2/amicited/scheduled-prompts/calendar | Get Scheduled Prompt Calendar|
|[**listScheduledPromptRuns**](#listscheduledpromptruns) | **GET** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/runs | List Scheduled Prompt Runs|
|[**listScheduledPrompts**](#listscheduledprompts) | **GET** /v2/amicited/scheduled-prompts | List Scheduled Prompts|
|[**runScheduledPromptNow**](#runscheduledpromptnow) | **POST** /v2/amicited/scheduled-prompts/{scheduled_prompt_id}/run | Run Scheduled Prompt Now|
|[**updateScheduledPrompt**](#updatescheduledprompt) | **PATCH** /v2/amicited/scheduled-prompts/{scheduled_prompt_id} | Update Scheduled Prompt|

# **createScheduledPrompt**
> ScheduledPrompt createScheduledPrompt(scheduledPromptCreateRequest)

Create an active scheduled prompt.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration,
    ScheduledPromptCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let scheduledPromptCreateRequest: ScheduledPromptCreateRequest; //

const { status, data } = await apiInstance.createScheduledPrompt(
    workspaceId,
    scheduledPromptCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptCreateRequest** | **ScheduledPromptCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPrompt**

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

# **deleteScheduledPrompt**
> deleteScheduledPrompt()

Delete a prompt while retaining its run history.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let scheduledPromptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteScheduledPrompt(
    scheduledPromptId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getScheduledPrompt**
> ScheduledPrompt getScheduledPrompt()

Get one scheduled prompt.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let scheduledPromptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getScheduledPrompt(
    scheduledPromptId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPrompt**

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

# **getScheduledPromptCalendar**
> ScheduledPromptCalendarResponse getScheduledPromptCalendar()

Return upcoming occurrences and recorded runs for a date range.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let domainId: string; // (default to undefined)
let start: string; // (default to undefined)
let end: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getScheduledPromptCalendar(
    domainId,
    start,
    end,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **start** | [**string**] |  | defaults to undefined|
| **end** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPromptCalendarResponse**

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

# **listScheduledPromptRuns**
> ScheduledPromptRunListResponse listScheduledPromptRuns()

List one scheduled prompt\'s runs, newest first.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let scheduledPromptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 20)

const { status, data } = await apiInstance.listScheduledPromptRuns(
    scheduledPromptId,
    workspaceId,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 20|


### Return type

**ScheduledPromptRunListResponse**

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

# **listScheduledPrompts**
> ScheduledPromptListResponse listScheduledPrompts()

List scheduled prompts for one AmICited domain.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listScheduledPrompts(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPromptListResponse**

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

# **runScheduledPromptNow**
> ScheduledPromptRun runScheduledPromptNow()

Queue an immediate run of an active scheduled prompt.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let scheduledPromptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runScheduledPromptNow(
    scheduledPromptId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPromptRun**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateScheduledPrompt**
> ScheduledPrompt updateScheduledPrompt(scheduledPromptUpdateRequest)

Edit, pause, or resume a scheduled prompt.

### Example

```typescript
import {
    AmICitedScheduledPromptsApi,
    Configuration,
    ScheduledPromptUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedScheduledPromptsApi(configuration);

let scheduledPromptId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let scheduledPromptUpdateRequest: ScheduledPromptUpdateRequest; //

const { status, data } = await apiInstance.updateScheduledPrompt(
    scheduledPromptId,
    workspaceId,
    scheduledPromptUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduledPromptUpdateRequest** | **ScheduledPromptUpdateRequest**|  | |
| **scheduledPromptId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ScheduledPrompt**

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

