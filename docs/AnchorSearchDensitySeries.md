# AnchorSearchDensitySeries

One match-mode and metric view of the same query/page population.  Count metrics expose arithmetic per-query/page means. Average position is impression-weighted and remains the observed position rather than a band midpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**match_mode** | **string** |  | [default to undefined]
**metric** | **string** |  | [default to undefined]
**eligible_count** | **number** |  | [default to undefined]
**excluded_count** | **number** |  | [default to undefined]
**cells** | [**Array&lt;AnchorSearchDensityCell&gt;**](AnchorSearchDensityCell.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchDensitySeries } from 'flowhunt';

const instance: AnchorSearchDensitySeries = {
    match_mode,
    metric,
    eligible_count,
    excluded_count,
    cells,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
