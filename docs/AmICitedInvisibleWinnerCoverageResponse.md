# AmICitedInvisibleWinnerCoverageResponse

How many matched queries each gate held back, counted before paging.  What lets an empty report say why it is empty: no matched query at all, queries still short of ``min_runs``, or queries cited above ``max_citation_rate``. ``most_runs`` is the waiting query closest to the floor, and ``expected_ready_on`` estimates when it gets there from its prompts\' schedules. Both are null when no query is waiting, and the date is null too when nothing will add runs (no runs yet, one-time prompts, or a report window that has closed or is too short to hold ``min_runs``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**matched_queries** | **number** |  | [default to undefined]
**below_run_floor** | **number** |  | [default to undefined]
**above_max_rate** | **number** |  | [default to undefined]
**most_runs** | **number** |  | [optional] [default to undefined]
**expected_ready_on** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedInvisibleWinnerCoverageResponse } from 'flowhunt';

const instance: AmICitedInvisibleWinnerCoverageResponse = {
    matched_queries,
    below_run_floor,
    above_max_rate,
    most_runs,
    expected_ready_on,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
