# AmICitedMarketingChannelCost

One custom marketing channel\'s spend for the selected window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**kind** | **string** |  | [default to undefined]
**spend_micros** | **number** | Part of the other-costs line: imported daily rows replace the channel\&#39;s costs on the days they cover. | [default to undefined]
**sub_labels** | [**Array&lt;AmICitedSubLabelCost&gt;**](AmICitedSubLabelCost.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedMarketingChannelCost } from 'flowhunt';

const instance: AmICitedMarketingChannelCost = {
    channel_id,
    name,
    kind,
    spend_micros,
    sub_labels,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
