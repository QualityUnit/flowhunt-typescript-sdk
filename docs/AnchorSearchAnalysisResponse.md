# AnchorSearchAnalysisResponse

Stable wire contract for anchor-analysis lifecycle and results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**analysis_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]
**scope** | **string** |  | [default to undefined]
**match_mode** | **string** |  | [default to undefined]
**metric_period** | [**AnchorSearchMetricPeriod**](AnchorSearchMetricPeriod.md) |  | [default to undefined]
**graph_snapshot** | [**AnchorSearchGraphSnapshot**](AnchorSearchGraphSnapshot.md) |  | [default to undefined]
**coverage** | [**AnchorSearchCoverage**](AnchorSearchCoverage.md) |  | [default to undefined]
**summaries** | [**Array&lt;AnchorSearchSummary&gt;**](AnchorSearchSummary.md) |  | [optional] [default to undefined]
**scatter** | [**AnchorSearchScatter**](AnchorSearchScatter.md) |  | [default to undefined]
**density** | [**AnchorSearchDensity**](AnchorSearchDensity.md) |  | [default to undefined]
**rows** | [**AnchorSearchRows**](AnchorSearchRows.md) |  | [default to undefined]
**error_code** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchAnalysisResponse } from 'flowhunt';

const instance: AnchorSearchAnalysisResponse = {
    analysis_id,
    status,
    created_at,
    expires_at,
    scope,
    match_mode,
    metric_period,
    graph_snapshot,
    coverage,
    summaries,
    scatter,
    density,
    rows,
    error_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
