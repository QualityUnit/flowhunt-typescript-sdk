# AmICitedDesktopApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**reportDesktopUsage**](#reportdesktopusage) | **POST** /v2/amicited/desktop/usage | Report Desktop Usage|

# **reportDesktopUsage**
> DesktopUsageEventResponse reportDesktopUsage(desktopUsageEventRequest)


### Example

```typescript
import {
    AmICitedDesktopApi,
    Configuration,
    DesktopUsageEventRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDesktopApi(configuration);

let desktopUsageEventRequest: DesktopUsageEventRequest; //

const { status, data } = await apiInstance.reportDesktopUsage(
    desktopUsageEventRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **desktopUsageEventRequest** | **DesktopUsageEventRequest**|  | |


### Return type

**DesktopUsageEventResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

