# AnchorSearchCoverage

Selected-scope completeness and exclusion counters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**observed_days** | **number** |  | [optional] [default to 0]
**expected_days** | **number** |  | [optional] [default to 0]
**queries** | **number** |  | [optional] [default to 0]
**pages** | **number** |  | [optional] [default to 0]
**graph_unknown_rows** | **number** |  | [optional] [default to 0]
**approximate_rows** | **number** |  | [optional] [default to 0]
**excluded_rows** | **number** |  | [optional] [default to 0]
**zero_link_rows** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AnchorSearchCoverage } from 'flowhunt';

const instance: AnchorSearchCoverage = {
    observed_days,
    expected_days,
    queries,
    pages,
    graph_unknown_rows,
    approximate_rows,
    excluded_rows,
    zero_link_rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
