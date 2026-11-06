# ContentScoreSchema

One requested score and, once finished, its result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**keyword** | **string** |  | [default to undefined]
**country** | **string** |  | [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**is_draft** | **boolean** |  | [default to undefined]
**article_id** | **string** |  | [optional] [default to undefined]
**source** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**band** | **string** |  | [optional] [default to undefined]
**expected_rank** | **number** |  | [optional] [default to undefined]
**rank_band_low** | **number** |  | [optional] [default to undefined]
**rank_band_high** | **number** |  | [optional] [default to undefined]
**p_top3** | **number** |  | [optional] [default to undefined]
**p_top10** | **number** |  | [optional] [default to undefined]
**model_version** | **number** |  | [optional] [default to undefined]
**ranking_ranges** | [**ContentScoreRankingRangesSchema**](ContentScoreRankingRangesSchema.md) |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**completed_at** | **string** |  | [optional] [default to undefined]
**result** | [**ContentScoreResultSchema**](ContentScoreResultSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreSchema } from 'flowhunt';

const instance: ContentScoreSchema = {
    score_id,
    domain_id,
    keyword,
    country,
    url,
    is_draft,
    article_id,
    source,
    status,
    error,
    band,
    expected_rank,
    rank_band_low,
    rank_band_high,
    p_top3,
    p_top10,
    model_version,
    ranking_ranges,
    created_at,
    completed_at,
    result,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
