# AmICitedIncrementalityComparison

Qualified before-and-after comparison without a holdout.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**qualification** | **string** |  | [default to undefined]
**earlier** | [**AmICitedAdIntensityPeriod**](AmICitedAdIntensityPeriod.md) |  | [default to undefined]
**later** | [**AmICitedAdIntensityPeriod**](AmICitedAdIntensityPeriod.md) |  | [default to undefined]
**spend_intensity_change_pct** | **number** |  | [default to undefined]
**confounders** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { AmICitedIncrementalityComparison } from 'flowhunt';

const instance: AmICitedIncrementalityComparison = {
    status,
    qualification,
    earlier,
    later,
    spend_intensity_change_pct,
    confounders,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
