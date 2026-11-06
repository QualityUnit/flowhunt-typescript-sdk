# AmICitedSentimentAnswerResponse

One AI answer in full, with every brand it named and its score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **string** |  | [default to undefined]
**prompt_id** | **string** |  | [default to undefined]
**prompt** | **string** |  | [optional] [default to undefined]
**provider** | **string** |  | [default to undefined]
**observed_at** | **string** |  | [default to undefined]
**response** | **string** |  | [default to undefined]
**brands** | [**Array&lt;AmICitedSentimentAnswerBrand&gt;**](AmICitedSentimentAnswerBrand.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedSentimentAnswerResponse } from 'flowhunt';

const instance: AmICitedSentimentAnswerResponse = {
    response_id,
    prompt_id,
    prompt,
    provider,
    observed_at,
    response,
    brands,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
