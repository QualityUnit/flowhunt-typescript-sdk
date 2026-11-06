# AmICitedEshopSegmentTransition

One cell of the matrix: everybody who made the same move.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_segment** | **string** |  | [default to undefined]
**to_segment** | **string** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**monetary_micros** | **number** | What these customers earned the shop between the two dates, not their lifetime worth. A cell that held its bucket without ordering carries zero, which is the fact. | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**is_acquisition** | **boolean** |  | [default to undefined]
**is_move** | **boolean** | Whether these customers changed bucket. False for an acquisition, which had no bucket to change out of. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentTransition } from 'flowhunt';

const instance: AmICitedEshopSegmentTransition = {
    from_segment,
    to_segment,
    customers,
    monetary_micros,
    contribution_micros,
    is_acquisition,
    is_move,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
