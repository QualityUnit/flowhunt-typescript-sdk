# AmICitedEshopDiagnosticsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getEshopDataHealth**](#geteshopdatahealth) | **GET** /v2/amicited/eshop-diagnostics/data-health | Get Eshop Data Health|
|[**recheckEshopDataHealth**](#recheckeshopdatahealth) | **POST** /v2/amicited/eshop-diagnostics/data-health/recheck | Recheck Eshop Data Health|

# **getEshopDataHealth**
> AmICitedWebDataHealthResponse getEshopDataHealth()

Return latest daily checks through shared report authorization.

### Example

```typescript
import {
    AmICitedEshopDiagnosticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopDiagnosticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)

const { status, data } = await apiInstance.getEshopDataHealth(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|


### Return type

**AmICitedWebDataHealthResponse**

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

# **recheckEshopDataHealth**
> AmICitedDataHealthRecheckResponse recheckEshopDataHealth(amICitedDataHealthRecheckRequest)

Queue stale or missing daily checks through shared authorization.

### Example

```typescript
import {
    AmICitedEshopDiagnosticsApi,
    Configuration,
    AmICitedDataHealthRecheckRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedEshopDiagnosticsApi(configuration);

let amICitedDataHealthRecheckRequest: AmICitedDataHealthRecheckRequest; //

const { status, data } = await apiInstance.recheckEshopDataHealth(
    amICitedDataHealthRecheckRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedDataHealthRecheckRequest** | **AmICitedDataHealthRecheckRequest**|  | |


### Return type

**AmICitedDataHealthRecheckResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

