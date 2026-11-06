# AmICitedTopSource

A top-cited source domain with its count and period-over-period delta.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **string** |  | [default to undefined]
**count** | **number** |  | [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**delta_pct** | **number** |  | [optional] [default to undefined]
**prev_count** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedTopSource } from 'flowhunt';

const instance: AmICitedTopSource = {
    domain_name,
    count,
    is_you,
    delta_pct,
    prev_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
