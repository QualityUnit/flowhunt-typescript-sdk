# AmICitedPaidGapCoverageResponse

How much of the period\'s paid spend the visible terms account for.  The list is a floor, not a census: both networks withhold a large share of search terms, and without this figure a reader takes forty rows for the whole of their unmet demand.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **string** |  | [optional] [default to undefined]
**paid_cost** | [**Array&lt;AmICitedPaidGapCurrencyResponse&gt;**](AmICitedPaidGapCurrencyResponse.md) |  | [optional] [default to undefined]
**search_term_cost_micros** | **number** |  | [optional] [default to undefined]
**redacted_share** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPaidGapCoverageResponse } from 'flowhunt';

const instance: AmICitedPaidGapCoverageResponse = {
    currency_code,
    paid_cost,
    search_term_cost_micros,
    redacted_share,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
