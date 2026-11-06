# AmICitedPromptSourceSignalSource

One cited URL with cached page signals and merged citation context.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**title** | **string** |  | [optional] [default to '']
**rank** | **any** |  | [optional] [default to undefined]
**is_page** | **boolean** |  | [optional] [default to false]
**is_owned** | **boolean** |  | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**measured_at** | **string** |  | [optional] [default to undefined]
**analysis_language** | **string** |  | [optional] [default to undefined]
**analysis_method** | **string** |  | [optional] [default to undefined]
**text_analysis_eligible_word_count** | **number** |  | [optional] [default to undefined]
**text_signal_unavailable_reasons** | **{ [key: string]: string; }** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptSourceSignalSource } from 'flowhunt';

const instance: AmICitedPromptSourceSignalSource = {
    url,
    title,
    rank,
    is_page,
    is_owned,
    providers,
    citations,
    avg_position,
    measured_at,
    analysis_language,
    analysis_method,
    text_analysis_eligible_word_count,
    text_signal_unavailable_reasons,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
