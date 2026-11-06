# AmICitedImportOptionResponse

One offered backfill window, priced against the property\'s own volume.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lookback_days** | **number** |  | [default to undefined]
**window_start** | **string** |  | [default to undefined]
**window_end** | **string** |  | [default to undefined]
**estimated_rows** | **number** |  | [default to undefined]
**estimated_rows_low** | **number** |  | [default to undefined]
**estimated_rows_high** | **number** |  | [default to undefined]
**cost_credits** | **number** |  | [default to undefined]
**credit_billing_basis** | **string** |  | [default to undefined]
**is_lower_bound** | **boolean** |  | [default to undefined]
**is_full_history** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedImportOptionResponse } from 'flowhunt';

const instance: AmICitedImportOptionResponse = {
    lookback_days,
    window_start,
    window_end,
    estimated_rows,
    estimated_rows_low,
    estimated_rows_high,
    cost_credits,
    credit_billing_basis,
    is_lower_bound,
    is_full_history,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
