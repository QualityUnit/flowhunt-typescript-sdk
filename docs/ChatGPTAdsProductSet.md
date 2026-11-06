# ChatGPTAdsProductSet

Which products from a feed an ad group advertises.  Only meaningful for a `mode=product_feed` campaign; the API rejects it elsewhere. A set with no filters is the whole feed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**product_feed_id** | **string** | The feed ID shown in Ads Manager under Feeds, and it must be the feed the campaign is linked to. Entered rather than picked because the public API has no endpoint that lists feeds. | [default to undefined]
**filters** | [**Array&lt;ChatGPTAdsProductFilter&gt;**](ChatGPTAdsProductFilter.md) | Conditions a product must satisfy, at most one per field — which caps the list at the number of filterable fields. | [optional] [default to undefined]

## Example

```typescript
import { ChatGPTAdsProductSet } from 'flowhunt';

const instance: ChatGPTAdsProductSet = {
    product_feed_id,
    filters,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
