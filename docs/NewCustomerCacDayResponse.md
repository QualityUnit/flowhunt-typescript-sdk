# NewCustomerCacDayResponse

Report daily spend and first-purchase customers without causal attribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**meta_observed** | **boolean** |  | [default to undefined]
**meta_spend_micros** | **number** |  | [default to undefined]
**new_customers** | **number** |  | [default to undefined]
**cac_micros** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { NewCustomerCacDayResponse } from 'flowhunt';

const instance: NewCustomerCacDayResponse = {
    date,
    meta_observed,
    meta_spend_micros,
    new_customers,
    cac_micros,
    unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
