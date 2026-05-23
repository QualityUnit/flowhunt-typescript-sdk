# AIProjectsLibraryApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAiProjectsTemplate**](#getaiprojectstemplate) | **GET** /v2/ai_projects_library/templates/{template_id} | Get Ai Projects Template|
|[**listAiProjectsTemplates**](#listaiprojectstemplates) | **GET** /v2/ai_projects_library/templates | List Ai Projects Templates|

# **getAiProjectsTemplate**
> AIProjectTemplateDetailResponse getAiProjectsTemplate()


### Example

```typescript
import {
    AIProjectsLibraryApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIProjectsLibraryApi(configuration);

let templateId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAiProjectsTemplate(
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

**AIProjectTemplateDetailResponse**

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

# **listAiProjectsTemplates**
> Array<AIProjectTemplateCardResponse> listAiProjectsTemplates()


### Example

```typescript
import {
    AIProjectsLibraryApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIProjectsLibraryApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAiProjectsTemplates(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AIProjectTemplateCardResponse>**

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

