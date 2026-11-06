# MmmPriorSensitivityRun

One auxiliary prior-scale fit evaluated on paired channel outputs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scale** | **number** |  | [default to undefined]
**passed** | **boolean** |  | [default to undefined]
**channel_incremental_outcome** | [**{ [key: string]: CredibleInterval; }**](CredibleInterval.md) |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmPriorSensitivityRun } from 'flowhunt';

const instance: MmmPriorSensitivityRun = {
    scale,
    passed,
    channel_incremental_outcome,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
