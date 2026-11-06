# ContentScoreRankingRangesSchema

Calibrated exclusive ranges, or why evidence was insufficient.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**probabilities** | [**ContentScoreRankingProbabilitiesSchema**](ContentScoreRankingProbabilitiesSchema.md) |  | [optional] [default to undefined]
**most_likely_range** | **string** |  | [optional] [default to undefined]
**reason** | **string** |  | [optional] [default to undefined]
**evidence** | [**ContentScoreRankingEvidenceSchema**](ContentScoreRankingEvidenceSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreRankingRangesSchema } from 'flowhunt';

const instance: ContentScoreRankingRangesSchema = {
    status,
    probabilities,
    most_likely_range,
    reason,
    evidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
