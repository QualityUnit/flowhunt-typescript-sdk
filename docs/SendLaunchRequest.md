# SendLaunchRequest

A composed campaign and the audience to send it to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**product** | **string** |  | [optional] [default to 'S']
**blocks** | [**Array&lt;CampaignBlock&gt;**](CampaignBlock.md) |  | [default to undefined]
**audience** | [**Audience**](Audience.md) |  | [default to undefined]

## Example

```typescript
import { SendLaunchRequest } from 'flowhunt';

const instance: SendLaunchRequest = {
    title,
    product,
    blocks,
    audience,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
