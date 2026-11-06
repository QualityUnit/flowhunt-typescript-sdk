# AdsetEfficiencyResponse

State the realized-order basis and currency for ranked ad sets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**realized_order_basis** | **string** |  | [default to undefined]
**items** | [**Array&lt;AdsetEfficiencyItemResponse&gt;**](AdsetEfficiencyItemResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**item_comparisons** | [**Array&lt;ComparisonResponseAdsetEfficiencyItemResponse&gt;**](ComparisonResponseAdsetEfficiencyItemResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AdsetEfficiencyResponse } from 'flowhunt';

const instance: AdsetEfficiencyResponse = {
    availability_reason,
    currency_code,
    realized_order_basis,
    items,
    filter_options,
    window_totals,
    item_comparisons,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
