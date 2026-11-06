# AmICitedClickWaterfallResponse

The click change between two periods, decomposed and reconciled.  ``delta_clicks`` equals the sum of every bucket\'s ``delta_clicks``, always: the residual Search Console\'s anonymisation leaves behind — and, at the query altitude, the paid clicks whose search term the ad network withheld — is carried by the ``unattributed`` bucket rather than absorbed into the other four.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude** | [**WaterfallAltitude**](WaterfallAltitude.md) |  | [default to undefined]
**current_period** | [**AmICitedWaterfallPeriodResponse**](AmICitedWaterfallPeriodResponse.md) |  | [default to undefined]
**prior_period** | [**AmICitedWaterfallPeriodResponse**](AmICitedWaterfallPeriodResponse.md) |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**buckets** | [**Array&lt;AmICitedWaterfallBucketResponse&gt;**](AmICitedWaterfallBucketResponse.md) |  | [default to undefined]
**unchanged_dimensions** | **number** |  | [default to undefined]
**impression_only_arrivals** | **number** |  | [optional] [default to 0]
**warnings** | [**Array&lt;WaterfallWarning&gt;**](WaterfallWarning.md) |  | [optional] [default to undefined]
**organic_platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**paid_platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedClickWaterfallResponse } from 'flowhunt';

const instance: AmICitedClickWaterfallResponse = {
    altitude,
    current_period,
    prior_period,
    delta_clicks,
    buckets,
    unchanged_dimensions,
    impression_only_arrivals,
    warnings,
    organic_platforms,
    paid_platforms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
