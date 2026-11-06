# MmmCampaignGroupSuggestionResponse

A background campaign-group suggestion; groups arrive on SUCCESS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**status** | [**TaskStatus**](TaskStatus.md) |  | [default to undefined]
**groups** | [**Array&lt;MmmSuggestedCampaignGroupResponse&gt;**](MmmSuggestedCampaignGroupResponse.md) |  | [optional] [default to undefined]
**error_message** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmCampaignGroupSuggestionResponse } from 'flowhunt';

const instance: MmmCampaignGroupSuggestionResponse = {
    id,
    status,
    groups,
    error_message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
