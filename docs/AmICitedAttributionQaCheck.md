# AmICitedAttributionQaCheck

One attribution check with evidence and a failure action.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**detail** | **string** |  | [default to undefined]
**remediation** | **string** |  | [default to undefined]
**observed** | [**{ [key: string]: ObservedValue; }**](ObservedValue.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedAttributionQaCheck } from 'flowhunt';

const instance: AmICitedAttributionQaCheck = {
    key,
    status,
    detail,
    remediation,
    observed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
