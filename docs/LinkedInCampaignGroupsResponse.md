# LinkedInCampaignGroupsResponse

Carry ranked campaign groups and their selected-window totals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInCampaignGroupRowResponse&gt;**](LinkedInCampaignGroupRowResponse.md) |  | [default to undefined]
**totals** | [**AdDeliveryMetricsResponse**](AdDeliveryMetricsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkedInCampaignGroupsResponse } from 'flowhunt';

const instance: LinkedInCampaignGroupsResponse = {
    filter_options,
    availability_reason,
    currency_code,
    rows,
    totals,
    window_totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
