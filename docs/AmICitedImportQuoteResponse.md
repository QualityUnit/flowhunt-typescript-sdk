# AmICitedImportQuoteResponse

A priced, time-limited offer to run one historical import.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**quote_id** | **string** |  | [default to undefined]
**platform** | **string** |  | [default to undefined]
**window_start** | **string** |  | [default to undefined]
**window_end** | **string** |  | [default to undefined]
**estimated_rows** | **number** |  | [default to undefined]
**estimated_rows_low** | **number** |  | [default to undefined]
**estimated_rows_high** | **number** |  | [default to undefined]
**measured** | **boolean** |  | [optional] [default to undefined]
**is_lower_bound** | **boolean** |  | [optional] [default to undefined]
**cost_credits** | **number** |  | [default to undefined]
**credit_billing_basis** | **string** |  | [default to undefined]
**max_rows_per_run** | **number** |  | [default to undefined]
**estimated_runs** | **number** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedImportQuoteResponse } from 'flowhunt';

const instance: AmICitedImportQuoteResponse = {
    quote_id,
    platform,
    window_start,
    window_end,
    estimated_rows,
    estimated_rows_low,
    estimated_rows_high,
    measured,
    is_lower_bound,
    cost_credits,
    credit_billing_basis,
    max_rows_per_run,
    estimated_runs,
    expires_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
