# NewCustomerCacResponse

State the attribution basis and currency for new-customer cost.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**attribution_basis** | **string** |  | [default to undefined]
**summary** | [**NewCustomerAcquisitionResponse**](NewCustomerAcquisitionResponse.md) |  | [default to undefined]
**days** | [**Array&lt;NewCustomerCacDayResponse&gt;**](NewCustomerCacDayResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { NewCustomerCacResponse } from 'flowhunt';

const instance: NewCustomerCacResponse = {
    availability_reason,
    currency_code,
    attribution_basis,
    summary,
    days,
    filter_options,
    window_totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
