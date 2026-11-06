# MarketingTestSendRequest

A composed campaign mailed to one test address, nobody else.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**product** | **string** |  | [optional] [default to 'S']
**blocks** | [**Array&lt;CampaignBlock&gt;**](CampaignBlock.md) |  | [default to undefined]
**test_email** | **string** |  | [default to undefined]

## Example

```typescript
import { MarketingTestSendRequest } from 'flowhunt';

const instance: MarketingTestSendRequest = {
    title,
    product,
    blocks,
    test_email,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
