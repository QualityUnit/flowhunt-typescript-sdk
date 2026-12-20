# BacklinkStatusHistoryDaySchema

How many backlinks stood in each status on one day, and what changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**pending** | **number** |  | [default to undefined]
**active** | **number** |  | [default to undefined]
**lost** | **number** |  | [default to undefined]
**not_found** | **number** |  | [default to undefined]
**unreachable** | **number** |  | [default to undefined]
**gained** | **number** |  | [default to undefined]
**restored** | **number** |  | [default to undefined]
**lost_events** | **number** |  | [default to undefined]
**unreachable_events** | **number** |  | [default to undefined]
**average_active_domain_rank** | **number** |  | [optional] [default to undefined]
**active_domain_ranked** | **number** |  | [default to undefined]

## Example

```typescript
import { BacklinkStatusHistoryDaySchema } from 'flowhunt';

const instance: BacklinkStatusHistoryDaySchema = {
    day,
    pending,
    active,
    lost,
    not_found,
    unreachable,
    gained,
    restored,
    lost_events,
    unreachable_events,
    average_active_domain_rank,
    active_domain_ranked,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
