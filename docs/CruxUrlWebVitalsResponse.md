# CruxUrlWebVitalsResponse

Field data for one URL; ``metrics`` is null when CrUX has none at all.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | **string** |  | [default to undefined]
**metrics** | [**CruxUrlWebVitals**](CruxUrlWebVitals.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CruxUrlWebVitalsResponse } from 'flowhunt';

const instance: CruxUrlWebVitalsResponse = {
    coverage,
    metrics,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
