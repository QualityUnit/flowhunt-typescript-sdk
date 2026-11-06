# AmICitedAcquisitionQueryRowResponse

One organic query\'s share of the acquisition value of its pages.  A NULL `keyword` is the engine\'s unallocatable row: clicks it reported for the pages without naming the query behind them, and the value that share of the traffic carried. It is shown rather than folded into the named queries, and its `intent` stays NULL along with it (#8853): display only, from the shared query-intent store.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**engine** | **string** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**average_position** | **number** |  | [default to undefined]
**estimated_value_micros** | **number** |  | [default to undefined]
**estimated_value_per_click_micros** | **number** |  | [default to undefined]
**unpriced_value_currencies** | **Array&lt;string | null&gt;** |  | [default to undefined]
**intent** | **string** |  | [default to undefined]
**intent_confidence** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAcquisitionQueryRowResponse } from 'flowhunt';

const instance: AmICitedAcquisitionQueryRowResponse = {
    keyword,
    engine,
    clicks,
    impressions,
    average_position,
    estimated_value_micros,
    estimated_value_per_click_micros,
    unpriced_value_currencies,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
