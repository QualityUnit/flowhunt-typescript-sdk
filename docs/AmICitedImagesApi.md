# AmICitedImagesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**generateAmicitedImages**](#generateamicitedimages) | **POST** /v2/amicited/images/generate | Generate Amicited Images|

# **generateAmicitedImages**
> AmICitedImageGenerateResponse generateAmicitedImages(amICitedImageGenerateRequest)

Generate images with Photomatic AI; spends PhotoAI credits.

### Example

```typescript
import {
    AmICitedImagesApi,
    Configuration,
    AmICitedImageGenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedImagesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedImageGenerateRequest: AmICitedImageGenerateRequest; //

const { status, data } = await apiInstance.generateAmicitedImages(
    workspaceId,
    amICitedImageGenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedImageGenerateRequest** | **AmICitedImageGenerateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedImageGenerateResponse**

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

