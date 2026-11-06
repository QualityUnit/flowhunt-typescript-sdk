# AmICitedWorkspaceOverviewApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAmicitedWorkspaceOverview**](#getamicitedworkspaceoverview) | **GET** /v2/amicited/workspace-overview | Get Amicited Workspace Overview|

# **getAmicitedWorkspaceOverview**
> AmICitedWorkspaceOverviewResponse getAmicitedWorkspaceOverview()

Return batched operational and analytics state for all workspace domains.

### Example

```typescript
import {
    AmICitedWorkspaceOverviewApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedWorkspaceOverviewApi(configuration);

let workspaceId: string; // (default to undefined)
let period: WorkspaceOverviewPeriod; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAmicitedWorkspaceOverview(
    workspaceId,
    period
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **period** | **WorkspaceOverviewPeriod** |  | (optional) defaults to undefined|


### Return type

**AmICitedWorkspaceOverviewResponse**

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

