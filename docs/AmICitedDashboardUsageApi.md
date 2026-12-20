# AmICitedDashboardUsageApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**reportDashboardUsage**](#reportdashboardusage) | **POST** /v2/amicited/dashboard/usage | Report Dashboard Usage|

# **reportDashboardUsage**
> DashboardUsageResponse reportDashboardUsage(dashboardUsageRequest)


### Example

```typescript
import {
    AmICitedDashboardUsageApi,
    Configuration,
    DashboardUsageRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDashboardUsageApi(configuration);

let workspaceId: string; // (default to undefined)
let dashboardUsageRequest: DashboardUsageRequest; //

const { status, data } = await apiInstance.reportDashboardUsage(
    workspaceId,
    dashboardUsageRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dashboardUsageRequest** | **DashboardUsageRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**DashboardUsageResponse**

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

