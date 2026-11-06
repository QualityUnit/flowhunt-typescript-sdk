# ContentScoreRankingEvidenceSchema

Coverage behind a calibrated range distribution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requested_depth** | **number** |  | [default to undefined]
**collected_results** | **number** |  | [default to undefined]
**measured_results** | **number** |  | [default to undefined]
**snapshot_source** | **string** |  | [default to undefined]
**complete** | **boolean** |  | [optional] [default to undefined]
**snapshot_age_days** | **number** |  | [default to undefined]
**authority_coverage** | **number** |  | [default to undefined]
**measurement_freshness_days** | **number** |  | [default to undefined]

## Example

```typescript
import { ContentScoreRankingEvidenceSchema } from 'flowhunt';

const instance: ContentScoreRankingEvidenceSchema = {
    requested_depth,
    collected_results,
    measured_results,
    snapshot_source,
    complete,
    snapshot_age_days,
    authority_coverage,
    measurement_freshness_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
