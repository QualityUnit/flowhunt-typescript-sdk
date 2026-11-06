# WorkspaceModelsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkDeleteWorkspaceModels**](#bulkdeleteworkspacemodels) | **POST** /v2/workspace_models/delete | Bulk Delete Workspace Models|
|[**createWorkspaceModel**](#createworkspacemodel) | **POST** /v2/workspace_models/create | Create Workspace Model|
|[**deleteWorkspaceModel**](#deleteworkspacemodel) | **DELETE** /v2/workspace_models/{workspace_model_id} | Delete Workspace Model|
|[**getAvailableModels**](#getavailablemodels) | **GET** /v2/workspace_models/available | Get Available Models|
|[**searchWorkspaceModels**](#searchworkspacemodels) | **POST** /v2/workspace_models/search | Search Workspace Models|
|[**setDefaultWorkspaceModel**](#setdefaultworkspacemodel) | **POST** /v2/workspace_models/{workspace_model_id}/set-default | Set Default Workspace Model|
|[**updateWorkspaceModel**](#updateworkspacemodel) | **PUT** /v2/workspace_models/{workspace_model_id} | Update Workspace Model|

# **bulkDeleteWorkspaceModels**
> Completed bulkDeleteWorkspaceModels(workspaceModelBulkDeleteRequest)

Delete several workspace models in one request.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration,
    WorkspaceModelBulkDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceModelBulkDeleteRequest: WorkspaceModelBulkDeleteRequest; //

const { status, data } = await apiInstance.bulkDeleteWorkspaceModels(
    workspaceId,
    workspaceModelBulkDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelBulkDeleteRequest** | **WorkspaceModelBulkDeleteRequest**|  | |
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

# **createWorkspaceModel**
> WorkspaceModelResponse createWorkspaceModel(workspaceModelCreateRequest)

Create a workspace model.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration,
    WorkspaceModelCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceModelCreateRequest: WorkspaceModelCreateRequest; //

const { status, data } = await apiInstance.createWorkspaceModel(
    workspaceId,
    workspaceModelCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelCreateRequest** | **WorkspaceModelCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceModelResponse**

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

# **deleteWorkspaceModel**
> Completed deleteWorkspaceModel()

Delete a single workspace model.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceModelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteWorkspaceModel(
    workspaceModelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelId** | [**string**] |  | defaults to undefined|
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

# **getAvailableModels**
> AvailableModelsResponse getAvailableModels()

Model catalog for the AI Agent / Deep Agent dropdown (workspace models + built-ins).

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAvailableModels(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AvailableModelsResponse**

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

# **searchWorkspaceModels**
> Array<WorkspaceModelResponse> searchWorkspaceModels(workspaceModelSearchRequest)

List the workspace\'s models, optionally filtered by name.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration,
    WorkspaceModelSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceModelSearchRequest: WorkspaceModelSearchRequest; //

const { status, data } = await apiInstance.searchWorkspaceModels(
    workspaceId,
    workspaceModelSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelSearchRequest** | **WorkspaceModelSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WorkspaceModelResponse>**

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

# **setDefaultWorkspaceModel**
> WorkspaceModelResponse setDefaultWorkspaceModel()

Mark a workspace model as the workspace default for AI / Deep Agent.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceModelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.setDefaultWorkspaceModel(
    workspaceModelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceModelResponse**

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

# **updateWorkspaceModel**
> WorkspaceModelResponse updateWorkspaceModel(workspaceModelUpdateRequest)

Update an existing workspace model.

### Example

```typescript
import {
    WorkspaceModelsApi,
    Configuration,
    WorkspaceModelUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspaceModelsApi(configuration);

let workspaceModelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let workspaceModelUpdateRequest: WorkspaceModelUpdateRequest; //

const { status, data } = await apiInstance.updateWorkspaceModel(
    workspaceModelId,
    workspaceId,
    workspaceModelUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceModelUpdateRequest** | **WorkspaceModelUpdateRequest**|  | |
| **workspaceModelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceModelResponse**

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

