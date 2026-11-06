# AmICitedDataChatApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelAmicitedDataChat**](#cancelamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/cancel | Cancel Amicited Data Chat|
|[**listAmicitedDataChatSessions**](#listamiciteddatachatsessions) | **GET** /v2/amicited/data-chat/sessions | List Amicited Data Chat Sessions|
|[**pollAmicitedDataChat**](#pollamiciteddatachat) | **POST** /v2/amicited/data-chat/{session_id}/events/{from_timestamp} | Poll Amicited Data Chat|
|[**startAmicitedDataChat**](#startamiciteddatachat) | **POST** /v2/amicited/data-chat | Start Amicited Data Chat|

# **cancelAmicitedDataChat**
> Completed cancelAmicitedDataChat()

Stop the turn running in this session.

### Example

```typescript
import {
    AmICitedDataChatApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDataChatApi(configuration);

let sessionId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelAmicitedDataChat(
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

# **listAmicitedDataChatSessions**
> Array<AmICitedDataChatSessionResponse> listAmicitedDataChatSessions()

Return the signed-in user\'s recent reports-chat conversations.

### Example

```typescript
import {
    AmICitedDataChatApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDataChatApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedDataChatSessions(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AmICitedDataChatSessionResponse>**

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

# **pollAmicitedDataChat**
> Array<FlowSessionEvent> pollAmicitedDataChat()

Return this session\'s events published since ``from_timestamp``.

### Example

```typescript
import {
    AmICitedDataChatApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDataChatApi(configuration);

let sessionId: string; // (default to undefined)
let fromTimestamp: number; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.pollAmicitedDataChat(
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

# **startAmicitedDataChat**
> ChatStartResponse startAmicitedDataChat(amICitedDataChatRequest)

Ask one question about this workspace\'s reports.

### Example

```typescript
import {
    AmICitedDataChatApi,
    Configuration,
    AmICitedDataChatRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDataChatApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedDataChatRequest: AmICitedDataChatRequest; //

const { status, data } = await apiInstance.startAmicitedDataChat(
    workspaceId,
    amICitedDataChatRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedDataChatRequest** | **AmICitedDataChatRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ChatStartResponse**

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

