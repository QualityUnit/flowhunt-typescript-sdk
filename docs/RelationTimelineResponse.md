# RelationTimelineResponse

One page of the workspace\'s canonical/alternate edges, newest change first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entries** | [**Array&lt;RelationTimelineEntrySchema&gt;**](RelationTimelineEntrySchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**traffic_window_days** | **number** |  | [default to undefined]

## Example

```typescript
import { RelationTimelineResponse } from 'flowhunt';

const instance: RelationTimelineResponse = {
    entries,
    total,
    limit,
    offset,
    traffic_window_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
