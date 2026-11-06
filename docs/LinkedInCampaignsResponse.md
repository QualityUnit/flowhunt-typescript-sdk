# LinkedInCampaignsResponse

Carry ranked LinkedIn campaign delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInCampaignRowResponse&gt;**](LinkedInCampaignRowResponse.md) |  | [default to undefined]
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkedInCampaignsResponse } from 'flowhunt';

const instance: LinkedInCampaignsResponse = {
    filter_options,
    availability_reason,
    currency_code,
    rows,
    totals,
    window_totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
