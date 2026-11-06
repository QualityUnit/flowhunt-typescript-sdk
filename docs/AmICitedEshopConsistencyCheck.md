# AmICitedEshopConsistencyCheck

One comparison between the geo mart and the daily mart it should agree with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**expected** | **number** |  | [default to undefined]
**actual** | **number** |  | [default to undefined]
**passed** | **boolean** | Whether the two marts agree for this window. | [default to undefined]

## Example

```typescript
import { AmICitedEshopConsistencyCheck } from 'flowhunt';

const instance: AmICitedEshopConsistencyCheck = {
    name,
    expected,
    actual,
    passed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
