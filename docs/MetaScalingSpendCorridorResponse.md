# MetaScalingSpendCorridorResponse

Daily spend range backed by a representative profitable tier.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**low_micros** | **number** |  | [default to undefined]
**high_micros** | **number** |  | [default to undefined]
**observation_days** | **number** |  | [default to undefined]
**profit_lower_bound_micros** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { MetaScalingSpendCorridorResponse } from 'flowhunt';

const instance: MetaScalingSpendCorridorResponse = {
    low_micros,
    high_micros,
    observation_days,
    profit_lower_bound_micros,
    unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
