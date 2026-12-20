# AmICitedLocalResultsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**submitAmicitedLocalResults**](#submitamicitedlocalresults) | **POST** /v2/amicited/local-results | Submit Amicited Local Results|

# **submitAmicitedLocalResults**
> AmICitedLocalResultsSubmitResponse submitAmicitedLocalResults(amICitedLocalResultsSubmitRequest)

Upload a batch of locally checked AI answers for one domain.

### Example

```typescript
import {
    AmICitedLocalResultsApi,
    Configuration,
    AmICitedLocalResultsSubmitRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLocalResultsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedLocalResultsSubmitRequest: AmICitedLocalResultsSubmitRequest; //

const { status, data } = await apiInstance.submitAmicitedLocalResults(
    workspaceId,
    amICitedLocalResultsSubmitRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedLocalResultsSubmitRequest** | **AmICitedLocalResultsSubmitRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedLocalResultsSubmitResponse**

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

