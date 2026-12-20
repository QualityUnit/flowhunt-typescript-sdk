# AnchorSearchGraphSnapshot

Site-audit graph version and its link-count accuracy.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scan_date** | **string** |  | [default to undefined]
**observed_at** | **string** |  | [default to undefined]
**link_state** | **string** |  | [optional] [default to LinkStateEnum_LatestRunObservations]
**accuracy** | **string** |  | [default to undefined]
**urls_fetched** | **number** |  | [default to undefined]
**urls_planned** | **number** |  | [default to undefined]

## Example

```typescript
import { AnchorSearchGraphSnapshot } from 'flowhunt';

const instance: AnchorSearchGraphSnapshot = {
    run_id,
    scan_date,
    observed_at,
    link_state,
    accuracy,
    urls_fetched,
    urls_planned,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
