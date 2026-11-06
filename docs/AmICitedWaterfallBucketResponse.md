# AmICitedWaterfallBucketResponse

One bucket\'s totals, and the dimensions that moved it most.  ``dimensions`` counts every dimension in the bucket; ``contributors`` lists only the largest movers. The ``unattributed`` bucket always has an empty list — its clicks belong to rows the platform declined to name.  ``channels`` splits the same totals between the engines that served them — one entry per platform with clicks in either window, omitted entirely for a platform with none in both.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bucket** | [**WaterfallBucket**](WaterfallBucket.md) |  | [default to undefined]
**dimensions** | **number** |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**prior_clicks** | **number** |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**contributors** | [**Array&lt;AmICitedWaterfallContributorResponse&gt;**](AmICitedWaterfallContributorResponse.md) |  | [optional] [default to undefined]
**contributor_count** | **number** |  | [optional] [default to 0]
**channels** | [**Array&lt;AmICitedWaterfallChannelResponse&gt;**](AmICitedWaterfallChannelResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWaterfallBucketResponse } from 'flowhunt';

const instance: AmICitedWaterfallBucketResponse = {
    bucket,
    dimensions,
    current_clicks,
    prior_clicks,
    delta_clicks,
    contributors,
    contributor_count,
    channels,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
