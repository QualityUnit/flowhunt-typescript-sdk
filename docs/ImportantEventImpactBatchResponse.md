# ImportantEventImpactBatchResponse

Every event in one window, measured for one metric, in one pass.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**metric** | [**ImpactMetricSchema**](ImpactMetricSchema.md) |  | [default to undefined]
**items** | [**Array&lt;BatchImpactItemSchema&gt;**](BatchImpactItemSchema.md) |  | [default to undefined]

## Example

```typescript
import { ImportantEventImpactBatchResponse } from 'flowhunt';

const instance: ImportantEventImpactBatchResponse = {
    metric,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
