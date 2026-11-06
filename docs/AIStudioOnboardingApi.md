# AIStudioOnboardingApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**generateAistudioSystemPrompt**](#generateaistudiosystemprompt) | **POST** /v2/aistudio/onboarding/generate-system-prompt | Generate Aistudio System Prompt|

# **generateAistudioSystemPrompt**
> AIStudioSystemPromptResponse generateAistudioSystemPrompt(aIStudioSystemPromptGenerateRequest)

Write a chatbot\'s system prompt from the wizard\'s answers (not persisted).  On any fetch/model failure we return 502 so the client can fall back to a hand-written prompt.

### Example

```typescript
import {
    AIStudioOnboardingApi,
    Configuration,
    AIStudioSystemPromptGenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AIStudioOnboardingApi(configuration);

let workspaceId: string; // (default to undefined)
let aIStudioSystemPromptGenerateRequest: AIStudioSystemPromptGenerateRequest; //

const { status, data } = await apiInstance.generateAistudioSystemPrompt(
    workspaceId,
    aIStudioSystemPromptGenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **aIStudioSystemPromptGenerateRequest** | **AIStudioSystemPromptGenerateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AIStudioSystemPromptResponse**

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

