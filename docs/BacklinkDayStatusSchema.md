# BacklinkDayStatusSchema

One day of backlink state and transition counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**active** | **number** |  | [default to undefined]
**lost** | **number** |  | [default to undefined]
**unreachable** | **number** |  | [default to undefined]
**gained_events** | **number** |  | [default to undefined]
**lost_events** | **number** |  | [default to undefined]
**restored_events** | **number** |  | [default to undefined]

## Example

```typescript
import { BacklinkDayStatusSchema } from 'flowhunt';

const instance: BacklinkDayStatusSchema = {
    day,
    active,
    lost,
    unreachable,
    gained_events,
    lost_events,
    restored_events,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
