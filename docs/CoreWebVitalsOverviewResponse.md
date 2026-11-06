# CoreWebVitalsOverviewResponse

Serialize the latest nullable p75 values and their CrUX coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**passes** | **boolean** |  | [optional] [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**lcp_p75_ms** | **number** |  | [optional] [default to undefined]
**inp_p75_ms** | **number** |  | [optional] [default to undefined]
**cls_p75** | **number** |  | [optional] [default to undefined]
**fcp_p75_ms** | **number** |  | [optional] [default to undefined]
**ttfb_p75_ms** | **number** |  | [optional] [default to undefined]
**coverage** | **string** |  | [optional] [default to undefined]
**lcp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**inp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**cls_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**fcp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**ttfb_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CoreWebVitalsOverviewResponse } from 'flowhunt';

const instance: CoreWebVitalsOverviewResponse = {
    availability,
    passes,
    fetched_at,
    lcp_p75_ms,
    inp_p75_ms,
    cls_p75,
    fcp_p75_ms,
    ttfb_p75_ms,
    coverage,
    lcp_distribution,
    inp_distribution,
    cls_distribution,
    fcp_distribution,
    ttfb_distribution,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
