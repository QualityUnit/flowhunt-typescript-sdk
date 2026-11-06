# AmICitedEshopDataAssertion

One warehouse check and the action to take when it fails.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**observed_value** | **number** |  | [default to undefined]
**expected_value** | **number** |  | [default to undefined]
**unit** | **string** |  | [default to undefined]
**observation_count** | **number** |  | [default to undefined]
**not_enough_reason** | **string** |  | [default to undefined]
**failure_action** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopDataAssertion } from 'flowhunt';

const instance: AmICitedEshopDataAssertion = {
    key,
    label,
    status,
    observed_value,
    expected_value,
    unit,
    observation_count,
    not_enough_reason,
    failure_action,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
