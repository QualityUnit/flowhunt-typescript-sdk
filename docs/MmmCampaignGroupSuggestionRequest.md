# MmmCampaignGroupSuggestionRequest

Ask for campaign groups of one platform over a model window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**strategy** | **string** |  | [optional] [default to StrategyEnum_Ai]
**start** | **string** |  | [default to undefined]
**end** | **string** |  | [default to undefined]
**assigned_campaign_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**taken_names** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**max_groups** | **number** |  | [default to undefined]

## Example

```typescript
import { MmmCampaignGroupSuggestionRequest } from 'flowhunt';

const instance: MmmCampaignGroupSuggestionRequest = {
    platform,
    strategy,
    start,
    end,
    assigned_campaign_ids,
    taken_names,
    max_groups,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
