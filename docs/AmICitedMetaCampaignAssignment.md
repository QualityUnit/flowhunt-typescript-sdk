# AmICitedMetaCampaignAssignment

One campaign: whether this domain imports it, why, and who else does.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**account_id** | **string** |  | [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**landing_hosts** | **Array&lt;string&gt;** |  | [default to undefined]
**match** | [**CampaignMatch**](CampaignMatch.md) | all (no scope), manual_include, manual_exclude, name, landing or none | [default to undefined]
**imported** | **boolean** |  | [default to undefined]
**other_domains** | [**Array&lt;AmICitedMetaCampaignOtherDomain&gt;**](AmICitedMetaCampaignOtherDomain.md) |  | [default to undefined]
**unassigned** | **boolean** | No domain of the workspace imports this campaign\&#39;s spend | [default to undefined]

## Example

```typescript
import { AmICitedMetaCampaignAssignment } from 'flowhunt';

const instance: AmICitedMetaCampaignAssignment = {
    campaign_id,
    name,
    account_id,
    status,
    landing_hosts,
    match,
    imported,
    other_domains,
    unassigned,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
