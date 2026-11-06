# ContentScoreSignalSourceSchema

One page whose model inputs are included in the comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to '']
**rank** | **number** |  | [optional] [default to undefined]
**is_page** | **boolean** |  | [default to undefined]
**analysis_language** | **string** |  | [optional] [default to undefined]
**analysis_method** | **string** |  | [optional] [default to undefined]
**text_analysis_eligible_word_count** | **number** |  | [optional] [default to undefined]
**text_signal_unavailable_reasons** | **{ [key: string]: string; }** |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreSignalSourceSchema } from 'flowhunt';

const instance: ContentScoreSignalSourceSchema = {
    url,
    title,
    rank,
    is_page,
    analysis_language,
    analysis_method,
    text_analysis_eligible_word_count,
    text_signal_unavailable_reasons,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
