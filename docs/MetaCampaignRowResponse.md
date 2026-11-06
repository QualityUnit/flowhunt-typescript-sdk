# MetaCampaignRowResponse

Carry one spend-ranked Meta campaign\'s selected-window delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**spend_micros** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**link_clicks** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**conversion_value_micros** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**cpc_micros** | **number** |  | [default to undefined]
**cpa_micros** | **number** |  | [default to undefined]
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**spend_share** | **number** |  | [default to undefined]
**first_day** | **string** |  | [default to undefined]
**last_day** | **string** |  | [default to undefined]
**comparison** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MetaCampaignRowResponse } from 'flowhunt';

const instance: MetaCampaignRowResponse = {
    spend_micros,
    impressions,
    clicks,
    link_clicks,
    conversions,
    conversion_value_micros,
    ctr,
    cpc_micros,
    cpa_micros,
    campaign_id,
    campaign_name,
    spend_share,
    first_day,
    last_day,
    comparison,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
