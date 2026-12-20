# AmICitedPromptDetailTotals

Aggregate totals across all engine responses for one prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**visibility** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**citations** | **number** |  | [default to undefined]
**engines_cited** | **number** |  | [default to undefined]
**engines_ran** | **number** |  | [default to undefined]
**engines_missing** | **number** |  | [optional] [default to 0]
**last_refreshed** | **string** |  | [optional] [default to undefined]
**ad_responses** | **number** |  | [optional] [default to 0]
**ad_runs** | **number** |  | [optional] [default to undefined]
**ad_response_share** | **number** |  | [optional] [default to 0.0]
**ads** | **number** |  | [optional] [default to 0]
**product_responses** | **number** |  | [optional] [default to 0]
**products** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AmICitedPromptDetailTotals } from 'flowhunt';

const instance: AmICitedPromptDetailTotals = {
    visibility,
    avg_position,
    citations,
    engines_cited,
    engines_ran,
    engines_missing,
    last_refreshed,
    ad_responses,
    ad_runs,
    ad_response_share,
    ads,
    product_responses,
    products,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
