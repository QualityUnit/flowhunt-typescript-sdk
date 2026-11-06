# ContentScoreResultSchema

What the model concluded about the page against the keyword\'s results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band** | **string** |  | [optional] [default to undefined]
**expected_rank** | **number** |  | [optional] [default to undefined]
**rank_band_80** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**p_top3** | **number** |  | [optional] [default to undefined]
**p_top10** | **number** |  | [optional] [default to undefined]
**content_rank** | **number** |  | [optional] [default to undefined]
**competitors_scored** | **number** |  | [default to undefined]
**model_version** | **number** |  | [default to undefined]
**snapshot_date** | **string** |  | [default to undefined]
**page** | [**ContentScorePageSchema**](ContentScorePageSchema.md) |  | [default to undefined]
**competitors** | [**Array&lt;ContentScoreCompetitorSchema&gt;**](ContentScoreCompetitorSchema.md) |  | [default to undefined]
**questions** | **Array&lt;string&gt;** |  | [default to undefined]
**fixes** | [**Array&lt;ContentScoreFixSchema&gt;**](ContentScoreFixSchema.md) |  | [default to undefined]
**writing_targets** | [**ContentScoreTargetsSchema**](ContentScoreTargetsSchema.md) |  | [default to undefined]
**brief** | [**ContentBriefSchema**](ContentBriefSchema.md) |  | [optional] [default to undefined]
**ai_citation** | [**ContentScoreAiCitationSchema**](ContentScoreAiCitationSchema.md) |  | [optional] [default to undefined]
**signal_comparison** | [**ContentScoreSignalComparisonSchema**](ContentScoreSignalComparisonSchema.md) |  | [optional] [default to undefined]
**ranking_ranges** | [**ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreResultSchema } from 'flowhunt';

const instance: ContentScoreResultSchema = {
    band,
    expected_rank,
    rank_band_80,
    p_top3,
    p_top10,
    content_rank,
    competitors_scored,
    model_version,
    snapshot_date,
    page,
    competitors,
    questions,
    fixes,
    writing_targets,
    brief,
    ai_citation,
    signal_comparison,
    ranking_ranges,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
