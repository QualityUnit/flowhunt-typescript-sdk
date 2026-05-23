# CustomModelsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkDeleteCustomModels**](#bulkdeletecustommodels) | **POST** /v2/custom-models/delete | Bulk Delete Custom Models|
|[**createCustomModel**](#createcustommodel) | **POST** /v2/custom-models/create | Create Custom Model|
|[**deleteCustomModel**](#deletecustommodel) | **DELETE** /v2/custom-models/{custom_model_id} | Delete Custom Model|
|[**getAvailableModels**](#getavailablemodels) | **GET** /v2/custom-models/available | Get Available Models|
|[**listOllamaModels**](#listollamamodels) | **POST** /v2/custom-models/list-ollama-models | List Ollama Models|
|[**searchCustomModels**](#searchcustommodels) | **POST** /v2/custom-models/search | Search Custom Models|
|[**updateCustomModel**](#updatecustommodel) | **PUT** /v2/custom-models/{custom_model_id} | Update Custom Model|

# **bulkDeleteCustomModels**
> Completed bulkDeleteCustomModels(customModelBulkDeleteRequest)


### Example

```typescript
import {
    CustomModelsApi,
    Configuration,
    CustomModelBulkDeleteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let customModelBulkDeleteRequest: CustomModelBulkDeleteRequest; //

const { status, data } = await apiInstance.bulkDeleteCustomModels(
    workspaceId,
    customModelBulkDeleteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customModelBulkDeleteRequest** | **CustomModelBulkDeleteRequest**|  | |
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

# **createCustomModel**
> CustomModelResponse createCustomModel(customModelCreateRequest)


### Example

```typescript
import {
    CustomModelsApi,
    Configuration,
    CustomModelCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let customModelCreateRequest: CustomModelCreateRequest; //

const { status, data } = await apiInstance.createCustomModel(
    workspaceId,
    customModelCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customModelCreateRequest** | **CustomModelCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CustomModelResponse**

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

# **deleteCustomModel**
> Completed deleteCustomModel()


### Example

```typescript
import {
    CustomModelsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let customModelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteCustomModel(
    customModelId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customModelId** | [**string**] |  | defaults to undefined|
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


### Example

```typescript
import {
    CustomModelsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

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

# **listOllamaModels**
> OllamaListModelsResponse listOllamaModels(ollamaListModelsRequest)


### Example

```typescript
import {
    CustomModelsApi,
    Configuration,
    OllamaListModelsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let ollamaListModelsRequest: OllamaListModelsRequest; //

const { status, data } = await apiInstance.listOllamaModels(
    workspaceId,
    ollamaListModelsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **ollamaListModelsRequest** | **OllamaListModelsRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**OllamaListModelsResponse**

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

# **searchCustomModels**
> Array<CustomModelResponse> searchCustomModels(customModelSearchRequest)


### Example

```typescript
import {
    CustomModelsApi,
    Configuration,
    CustomModelSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let workspaceId: string; // (default to undefined)
let customModelSearchRequest: CustomModelSearchRequest; //

const { status, data } = await apiInstance.searchCustomModels(
    workspaceId,
    customModelSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customModelSearchRequest** | **CustomModelSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<CustomModelResponse>**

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

# **updateCustomModel**
> CustomModelResponse updateCustomModel(customModelUpdateRequest)


### Example

```typescript
import {
    CustomModelsApi,
    Configuration,
    CustomModelUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new CustomModelsApi(configuration);

let customModelId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let customModelUpdateRequest: CustomModelUpdateRequest; //

const { status, data } = await apiInstance.updateCustomModel(
    customModelId,
    workspaceId,
    customModelUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customModelUpdateRequest** | **CustomModelUpdateRequest**|  | |
| **customModelId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CustomModelResponse**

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

