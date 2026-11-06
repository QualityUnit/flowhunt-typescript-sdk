# MmmCampaignResponse

One ad campaign a platform can be split by, with its weekly coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**campaign_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**spend_micros** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**currencies** | **Array&lt;string&gt;** |  | [default to undefined]
**first_date** | **string** |  | [default to undefined]
**last_date** | **string** |  | [default to undefined]
**active_weeks** | **Array&lt;string&gt;** |  | [default to undefined]
**measurable_alone** | **boolean** |  | [default to undefined]

## Example

```typescript
import { MmmCampaignResponse } from 'flowhunt';

const instance: MmmCampaignResponse = {
    platform,
    campaign_id,
    name,
    spend_micros,
    impressions,
    currencies,
    first_date,
    last_date,
    active_weeks,
    measurable_alone,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
