# PromptCoverageEntryResponse

One fan-out sub-question\'s coverage verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fan_out_query_id** | **string** |  | [default to undefined]
**query_text** | **string** |  | [default to undefined]
**state** | [**AmICitedCoverageState**](AmICitedCoverageState.md) |  | [default to undefined]
**best_page_url** | **string** |  | [optional] [default to undefined]
**similarity** | **number** |  | [optional] [default to 0.0]

## Example

```typescript
import { PromptCoverageEntryResponse } from 'flowhunt';

const instance: PromptCoverageEntryResponse = {
    fan_out_query_id,
    query_text,
    state,
    best_page_url,
    similarity,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
