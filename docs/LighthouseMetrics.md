# LighthouseMetrics

Lab timing metrics reported by Lighthouse; INP is deliberately absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fcp_ms** | **number** |  | [optional] [default to undefined]
**lcp_ms** | **number** |  | [optional] [default to undefined]
**tbt_ms** | **number** |  | [optional] [default to undefined]
**cls** | **number** |  | [optional] [default to undefined]
**speed_index_ms** | **number** |  | [optional] [default to undefined]
**tti_ms** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { LighthouseMetrics } from 'flowhunt';

const instance: LighthouseMetrics = {
    fcp_ms,
    lcp_ms,
    tbt_ms,
    cls,
    speed_index_ms,
    tti_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
