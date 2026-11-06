# ChatGPTAdsHintSuggestion

One question offered as a context hint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **string** | The question, as tracked or generated. | [default to undefined]
**source** | **string** | &#x60;prompt&#x60; for a question the domain tracks directly, &#x60;fan_out&#x60; for one AmICited derived from a tracked prompt. | [optional] [default to 'fan_out']
**category** | **string** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]
**query_relevancy** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsHintSuggestion } from 'flowhunt';

const instance: ChatGPTAdsHintSuggestion = {
    query_text,
    source,
    category,
    search_volume,
    cpc,
    competition,
    query_relevancy,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
