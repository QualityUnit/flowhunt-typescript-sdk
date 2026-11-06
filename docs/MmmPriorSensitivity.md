# MmmPriorSensitivity

Review heuristic across explicitly fitted coefficient-prior scales.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**materially_sensitive** | **boolean** |  | [optional] [default to false]
**threshold** | **string** |  | [optional] [default to 'material when a channel mean changes sign or moves more than 50 percent relative to the central-prior mean']
**runs** | [**Array&lt;MmmPriorSensitivityRun&gt;**](MmmPriorSensitivityRun.md) |  | [optional] [default to undefined]
**messages** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmPriorSensitivity } from 'flowhunt';

const instance: MmmPriorSensitivity = {
    materially_sensitive,
    threshold,
    runs,
    messages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
