# AmICitedEshopSegmentRecencyBand

One band of days since the last order, and who is in it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_days** | **number** |  | [default to undefined]
**to_days** | **number** |  | [default to undefined]
**customers** | **number** |  | [default to undefined]
**is_tail** | **boolean** | The final band holds everyone past the axis, not only those inside its own days, so the bands still sum to the segment. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentRecencyBand } from 'flowhunt';

const instance: AmICitedEshopSegmentRecencyBand = {
    from_days,
    to_days,
    customers,
    is_tail,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
