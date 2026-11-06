# LinkedInBudgetsResponse

Carry current LinkedIn campaign and campaign-group budget health.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**snapshot_date** | **string** |  | [default to undefined]
**campaigns** | [**Array&lt;LinkedInBudgetCampaignResponse&gt;**](LinkedInBudgetCampaignResponse.md) |  | [default to undefined]
**groups** | [**Array&lt;LinkedInBudgetGroupResponse&gt;**](LinkedInBudgetGroupResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInBudgetsResponse } from 'flowhunt';

const instance: LinkedInBudgetsResponse = {
    filter_options,
    availability_reason,
    currency_code,
    snapshot_date,
    campaigns,
    groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
