# AmICitedPromptGenerateRequest

Request body to generate AmICited prompt suggestions from a URL.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | Homepage URL to analyze | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**max_suggestions** | **number** | How many prompts to generate | [optional] [default to 5]
**include_preview** | **boolean** | Generate a sample answer | [optional] [default to true]
**country** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptGenerateRequest } from 'flowhunt';

const instance: AmICitedPromptGenerateRequest = {
    url,
    brand_name,
    max_suggestions,
    include_preview,
    country,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
