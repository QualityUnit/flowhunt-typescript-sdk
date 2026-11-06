# WebVitalsSensitivityResponse

Persisted exact-URL Web Vitals evidence for one prompt snapshot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | [default to undefined]
**inp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | [default to undefined]
**cls** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | [default to undefined]
**fcp** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | [default to undefined]
**ttfb** | [**WebVitalsSensitivityMetricResponse**](WebVitalsSensitivityMetricResponse.md) |  | [default to undefined]
**top_urls** | **number** |  | [default to undefined]
**source_at** | **string** |  | [optional] [default to undefined]
**computed_at** | **string** |  | [default to undefined]
**algorithm_version** | **number** |  | [default to undefined]

## Example

```typescript
import { WebVitalsSensitivityResponse } from 'flowhunt';

const instance: WebVitalsSensitivityResponse = {
    lcp,
    inp,
    cls,
    fcp,
    ttfb,
    top_urls,
    source_at,
    computed_at,
    algorithm_version,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
