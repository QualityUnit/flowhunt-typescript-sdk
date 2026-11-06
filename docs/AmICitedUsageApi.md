# AmICitedUsageApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAmicitedUsage**](#getamicitedusage) | **GET** /v2/amicited/usage | Get Amicited Usage|

# **getAmicitedUsage**
> AmICitedUsageResponse getAmicitedUsage()

Return the workspace owner\'s AmICited plan allowances and monthly usage.

### Example

```typescript
import {
    AmICitedUsageApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedUsageApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedUsage(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedUsageResponse**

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

