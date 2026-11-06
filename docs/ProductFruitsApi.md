# ProductFruitsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listProductFruitsKbCategories**](#listproductfruitskbcategories) | **GET** /v2/integrations/product-fruits/kb/categories | List Product Fruits Kb Categories|
|[**listProductFruitsKbLanguages**](#listproductfruitskblanguages) | **GET** /v2/integrations/product-fruits/kb/languages | List Product Fruits Kb Languages|

# **listProductFruitsKbCategories**
> Array<ProductFruitsKBCategoryResponse> listProductFruitsKbCategories()

List the workspace\'s Product Fruits knowledge base categories.

### Example

```typescript
import {
    ProductFruitsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProductFruitsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listProductFruitsKbCategories(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ProductFruitsKBCategoryResponse>**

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

# **listProductFruitsKbLanguages**
> ProductFruitsKBLanguagesResponse listProductFruitsKbLanguages()

List the language codes the workspace\'s knowledge base publishes in.

### Example

```typescript
import {
    ProductFruitsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProductFruitsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listProductFruitsKbLanguages(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProductFruitsKBLanguagesResponse**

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

