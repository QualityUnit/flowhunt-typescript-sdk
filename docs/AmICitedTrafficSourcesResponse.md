# AmICitedTrafficSourcesResponse

Every source that sent traffic in the window, busiest first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sources** | [**Array&lt;AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries&gt;**](AppPresentationSchemasResponsesAmicitedTrafficSourcesAmICitedTrafficSourceSeries.md) |  | [default to undefined]
**countries** | [**Array&lt;AmICitedTrafficSegmentRow&gt;**](AmICitedTrafficSegmentRow.md) | The busiest countries, organic only: the ad campaign mart carries no country, so a paid source cannot appear here. | [default to undefined]
**devices** | [**Array&lt;AmICitedTrafficSegmentRow&gt;**](AmICitedTrafficSegmentRow.md) | The same, by device class. | [default to undefined]
**page_types** | [**Array&lt;AmICitedTrafficPageTypeRow&gt;**](AmICitedTrafficPageTypeRow.md) | Which kind of page each source sent traffic to. Organic only and at the page grain: a label belongs to a URL, and neither the site rows nor the ad campaign rows carry one. | [default to undefined]
**channels** | [**Array&lt;AmICitedTrafficChannelRow&gt;**](AmICitedTrafficChannelRow.md) | What GA4 classified the site\&#39;s sessions as, which is the half the warehouse cannot see: direct, referral, social, email and AI assistants. Sessions, not clicks, and empty without a GA4 connection. | [default to undefined]
**paid_excluded_by_segment** | **boolean** | True when a country or device narrowed the read, which drops every ad platform from &#x60;sources&#x60; because the ad mart carries neither column. | [default to undefined]
**prior_clicks** | **number** |  | [optional] [default to undefined]
**prior_impressions** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedTrafficSourcesResponse } from 'flowhunt';

const instance: AmICitedTrafficSourcesResponse = {
    sources,
    countries,
    devices,
    page_types,
    channels,
    paid_excluded_by_segment,
    prior_clicks,
    prior_impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
