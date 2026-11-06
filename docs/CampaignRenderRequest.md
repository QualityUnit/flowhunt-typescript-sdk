# CampaignRenderRequest

A draft to render for preview. No audience — nothing is queued.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**product** | **string** |  | [optional] [default to 'S']
**blocks** | [**Array&lt;CampaignBlock&gt;**](CampaignBlock.md) |  | [default to undefined]

## Example

```typescript
import { CampaignRenderRequest } from 'flowhunt';

const instance: CampaignRenderRequest = {
    title,
    product,
    blocks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
