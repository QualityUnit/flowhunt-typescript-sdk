# AmICitedTrafficSeriesResponse

Every daily figure the traffic reports are counted in.  One series per report rather than one shared line: a card showing clicks above a report about how many keywords rank says nothing about what that report is for, and nine such cards read as nine copies of one number.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keywords** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct keywords that ranked that day. | [default to undefined]
**striking_distance** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Keywords inside the striking-distance band, counted with the same bounds the report itself uses. | [default to undefined]
**top_3** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Keywords ranking at position 3 or better. Cumulative, so a keyword at 2 is counted here and in every wider band -- disjoint bands would dip when a keyword improved out of one into the next. | [default to undefined]
**top_10** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**top_20** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**top_100** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**clicks** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**impressions** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**ai_search_impressions** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Impressions of the searches carrying a &#x60;site:&#x60; operator, which is how an assistant\&#39;s fan-out reaches Search Console. The AI searches card\&#39;s own figure: impressions rather than a keyword count, because a model reads those results instead of clicking them. Empty on a page-scoped read, which cannot answer it. | [default to undefined]
**pages** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct pages that ranked that day. The mart holds a page because an engine showed it, so this is the pages that took impressions. | [default to undefined]
**click_pages** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one organic click that day. The subset of &#x60;pages&#x60; a reader means by traffic, and much the smaller of the two. | [default to undefined]
**directories** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct directories that ranked that day. Organic only: a directory is derived from the page on the organic write path and no paid row carries one. | [default to undefined]
**paid_pages** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct pages the ads platforms served an impression for that day. | [default to undefined]
**paid_click_pages** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) | Distinct pages that took at least one paid click that day, the paid counterpart of &#x60;click_pages&#x60;. | [default to undefined]
**paid_keywords** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**paid_clicks** | [**Array&lt;AmICitedTrafficSeriesPoint&gt;**](AmICitedTrafficSeriesPoint.md) |  | [default to undefined]
**sources** | [**Array&lt;AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries&gt;**](AppPresentationSchemasResponsesAmicitedTrafficSeriesAmICitedTrafficSourceSeries.md) | What each connected source reported, figure by figure, so the report directory can give every one of a source\&#39;s cards the figure its own report is about. A keyword the site both ranks for and bids on counts once per source, which is what the question means. | [default to undefined]
**scopes** | [**Array&lt;AmICitedTrafficScopeSeries&gt;**](AmICitedTrafficScopeSeries.md) | One entry per URL in &#x60;scope_values&#x60;, in the order asked; the figures above are empty on such a read. | [optional] [default to undefined]

## Example

```typescript
import { AmICitedTrafficSeriesResponse } from 'flowhunt';

const instance: AmICitedTrafficSeriesResponse = {
    keywords,
    striking_distance,
    top_3,
    top_10,
    top_20,
    top_100,
    clicks,
    impressions,
    ai_search_impressions,
    pages,
    click_pages,
    directories,
    paid_pages,
    paid_click_pages,
    paid_keywords,
    paid_clicks,
    sources,
    scopes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
