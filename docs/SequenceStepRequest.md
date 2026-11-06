# SequenceStepRequest

One sign-up sequence email: when it goes out and what it says.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**product** | **string** |  | [optional] [default to 'S']
**blocks** | [**Array&lt;CampaignBlock&gt;**](CampaignBlock.md) |  | [default to undefined]
**day_offset** | **number** |  | [default to undefined]

## Example

```typescript
import { SequenceStepRequest } from 'flowhunt';

const instance: SequenceStepRequest = {
    title,
    product,
    blocks,
    day_offset,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
