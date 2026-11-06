# MmmDiagnostics

Convergence gate and review requirements for a posterior fit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**passed** | **boolean** |  | [default to undefined]
**max_r_hat** | **number** |  | [default to undefined]
**min_effective_sample_size** | **number** |  | [default to undefined]
**divergences** | **number** |  | [default to undefined]
**requires_review** | **boolean** |  | [optional] [default to true]
**messages** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmDiagnostics } from 'flowhunt';

const instance: MmmDiagnostics = {
    passed,
    max_r_hat,
    min_effective_sample_size,
    divergences,
    requires_review,
    messages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
