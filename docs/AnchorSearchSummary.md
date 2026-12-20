# AnchorSearchSummary

Population statistics for one scope and anchor match mode.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **string** |  | [default to undefined]
**match_mode** | **string** |  | [default to undefined]
**population** | **number** |  | [default to undefined]
**measured_population** | **number** |  | [default to undefined]
**zero_link_rows** | **number** |  | [default to undefined]
**correlations** | [**AnchorSearchCorrelations**](AnchorSearchCorrelations.md) |  | [default to undefined]
**referring_page_correlations** | [**AnchorSearchCorrelations**](AnchorSearchCorrelations.md) |  | [optional] [default to undefined]
**bins** | [**Array&lt;AnchorSearchBin&gt;**](AnchorSearchBin.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchSummary } from 'flowhunt';

const instance: AnchorSearchSummary = {
    scope,
    match_mode,
    population,
    measured_population,
    zero_link_rows,
    correlations,
    referring_page_correlations,
    bins,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
