# AmICitedWaterfallChannelResponse

One platform\'s share of a bucket that was decided site-wide.  ``platform`` is the warehouse\'s own token (``gsc``, ``bing_wmt``, and at the query altitude ``google_ads`` and ``bing_ads`` too), so the client owns the display copy. The bucket is not re-decided per platform, which is why ``delta_clicks`` may oppose the bucket\'s own sign — a query that grew overall can have declined on one engine. It is reported signed, and the entries still sum exactly to the bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**prior_clicks** | **number** |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedWaterfallChannelResponse } from 'flowhunt';

const instance: AmICitedWaterfallChannelResponse = {
    platform,
    current_clicks,
    prior_clicks,
    delta_clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
