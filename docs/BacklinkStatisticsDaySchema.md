# BacklinkStatisticsDaySchema

One day of added links and status-change events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**day** | **string** |  | [default to undefined]
**added** | **number** |  | [default to undefined]
**added_by** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**gained** | **number** |  | [default to undefined]
**restored** | **number** |  | [default to undefined]
**lost** | **number** |  | [default to undefined]
**unreachable** | **number** |  | [default to undefined]
**domain_rank_sum** | **number** |  | [default to undefined]
**domain_ranked** | **number** |  | [default to undefined]

## Example

```typescript
import { BacklinkStatisticsDaySchema } from 'flowhunt';

const instance: BacklinkStatisticsDaySchema = {
    day,
    added,
    added_by,
    gained,
    restored,
    lost,
    unreachable,
    domain_rank_sum,
    domain_ranked,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
