# MetaCampaignsResponse

Carry Meta campaign rows, current totals, and optional baseline totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**rows** | [**Array&lt;MetaCampaignRowResponse&gt;**](MetaCampaignRowResponse.md) |  | [default to undefined]
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | [default to undefined]
**filter_options** | [**MetaFilterOptionsResponse**](MetaFilterOptionsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MetaCampaignsResponse } from 'flowhunt';

const instance: MetaCampaignsResponse = {
    availability_reason,
    currency_code,
    rows,
    totals,
    filter_options,
    window_totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
