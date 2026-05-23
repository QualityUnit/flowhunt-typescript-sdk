# AIStudioLibraryApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAiStudioTemplate**](#getaistudiotemplate) | **GET** /v2/ai_studio_library/templates/{template_id} | Get Ai Studio Template|
|[**listAiStudioTemplates**](#listaistudiotemplates) | **GET** /v2/ai_studio_library/templates | List Ai Studio Templates|

# **getAiStudioTemplate**
> AIStudioFlowTemplateResponse getAiStudioTemplate()


### Example

```typescript
import {
    AIStudioLibraryApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioLibraryApi(configuration);

let templateId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAiStudioTemplate(
    templateId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **templateId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AIStudioFlowTemplateResponse**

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

# **listAiStudioTemplates**
> Array<AIStudioFlowTemplateResponse> listAiStudioTemplates()


### Example

```typescript
import {
    AIStudioLibraryApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioLibraryApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAiStudioTemplates(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AIStudioFlowTemplateResponse>**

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

