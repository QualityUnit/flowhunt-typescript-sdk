# LighthouseFieldData

CrUX field metrics embedded in the PageSpeed response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | **string** |  | [optional] [default to undefined]
**lcp_ms** | **number** |  | [optional] [default to undefined]
**inp_ms** | **number** |  | [optional] [default to undefined]
**cls** | **number** |  | [optional] [default to undefined]
**fcp_ms** | **number** |  | [optional] [default to undefined]
**ttfb_ms** | **number** |  | [optional] [default to undefined]
**lcp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**inp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**cls_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**fcp_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**ttfb_distribution** | **Array&lt;any&gt;** |  | [optional] [default to undefined]
**overall** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LighthouseFieldData } from 'flowhunt';

const instance: LighthouseFieldData = {
    scope,
    lcp_ms,
    inp_ms,
    cls,
    fcp_ms,
    ttfb_ms,
    lcp_distribution,
    inp_distribution,
    cls_distribution,
    fcp_distribution,
    ttfb_distribution,
    overall,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
