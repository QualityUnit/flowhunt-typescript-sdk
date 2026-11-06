# AmICitedContentChangesResponse

The content programme\'s scorecard, its cohorts, and one page of rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedContentChangeDateRangeResponse**](AmICitedContentChangeDateRangeResponse.md) |  | [default to undefined]
**directory** | **string** |  | [default to undefined]
**change_types** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**settling_days** | **number** |  | [default to undefined]
**sitemap_observed_since** | **string** |  | [optional] [default to undefined]
**edits_observed_since** | **string** |  | [optional] [default to undefined]
**impressions_observed_since** | **string** |  | [optional] [default to undefined]
**scorecards** | [**{ [key: string]: AmICitedContentChangeScorecardResponse; }**](AmICitedContentChangeScorecardResponse.md) |  | [optional] [default to undefined]
**cohorts** | [**Array&lt;AmICitedContentChangeCohortResponse&gt;**](AmICitedContentChangeCohortResponse.md) |  | [optional] [default to undefined]
**age_bands** | [**Array&lt;AmICitedContentChangeAgeBandResponse&gt;**](AmICitedContentChangeAgeBandResponse.md) |  | [optional] [default to undefined]
**directories** | [**Array&lt;AmICitedContentChangeDirectoryResponse&gt;**](AmICitedContentChangeDirectoryResponse.md) |  | [optional] [default to undefined]
**directories_total** | **number** |  | [optional] [default to 0]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**impact_days** | **number** |  | [optional] [default to 0]
**timeline** | [**Array&lt;AmICitedContentChangeTimelineDayResponse&gt;**](AmICitedContentChangeTimelineDayResponse.md) |  | [optional] [default to undefined]
**impact** | [**Array&lt;AmICitedContentChangeImpactResponse&gt;**](AmICitedContentChangeImpactResponse.md) |  | [optional] [default to undefined]
**monthly_impact** | [**Array&lt;AmICitedContentChangeMonthlyImpactResponse&gt;**](AmICitedContentChangeMonthlyImpactResponse.md) |  | [optional] [default to undefined]
**impact_points** | [**Array&lt;AmICitedContentChangeImpactPointResponse&gt;**](AmICitedContentChangeImpactPointResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedContentChangeRowResponse&gt;**](AmICitedContentChangeRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedContentChangesResponse } from 'flowhunt';

const instance: AmICitedContentChangesResponse = {
    date_range,
    directory,
    change_types,
    settling_days,
    sitemap_observed_since,
    edits_observed_since,
    impressions_observed_since,
    scorecards,
    cohorts,
    age_bands,
    directories,
    directories_total,
    warnings,
    impact_days,
    timeline,
    impact,
    monthly_impact,
    impact_points,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
