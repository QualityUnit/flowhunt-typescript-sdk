# AIStudioSystemPromptGenerateRequest

Body for POST /v2/aistudio/onboarding/generate-system-prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**description** | **string** | What the user said their chatbot should do. | [default to undefined]
**website_url** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AIStudioSystemPromptGenerateRequest } from 'flowhunt';

const instance: AIStudioSystemPromptGenerateRequest = {
    description,
    website_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
