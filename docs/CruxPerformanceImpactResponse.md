# CruxPerformanceImpactResponse

Response for the prompt performance-impact heatmap; available is false when no CrUX data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **boolean** |  | [default to undefined]
**rows** | [**Array&lt;CruxPromptRow&gt;**](CruxPromptRow.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CruxPerformanceImpactResponse } from 'flowhunt';

const instance: CruxPerformanceImpactResponse = {
    available,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
