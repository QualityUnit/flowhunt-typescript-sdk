# AmICitedEshopLedgerResponse

One page of the ledger, and how many days the window holds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rows** | [**Array&lt;AmICitedEshopLedgerRow&gt;**](AmICitedEshopLedgerRow.md) |  | [default to undefined]
**total_days** | **number** | Days in the window, so a client can page without guessing. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**lifecycle_proxy** | [**Array&lt;AmICitedEshopLifecycleProxy&gt;**](AmICitedEshopLifecycleProxy.md) |  | [optional] [default to undefined]
**buyer_unit_economics** | [**Array&lt;AmICitedEshopBuyerUnitEconomics&gt;**](AmICitedEshopBuyerUnitEconomics.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopLedgerResponse } from 'flowhunt';

const instance: AmICitedEshopLedgerResponse = {
    rows,
    total_days,
    currency_code,
    lifecycle_proxy,
    buyer_unit_economics,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
