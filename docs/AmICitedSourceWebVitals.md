# AmICitedSourceWebVitals

CrUX p75 Web Vitals for one source/competitor row (null when unmeasured).  Present only when the URL (or the domain\'s homepage) has a stored ``success`` CrUX record; ``None`` on the row otherwise so the UI hides the Web Vitals cells rather than showing empty squares.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**lcp_p75_ms** | **number** |  | [optional] [default to undefined]
**inp_p75_ms** | **number** |  | [optional] [default to undefined]
**cls_p75** | **number** |  | [optional] [default to undefined]
**fcp_p75_ms** | **number** |  | [optional] [default to undefined]
**ttfb_p75_ms** | **number** |  | [optional] [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**core_web_vitals_pass** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSourceWebVitals } from 'flowhunt';

const instance: AmICitedSourceWebVitals = {
    lcp_p75_ms,
    inp_p75_ms,
    cls_p75,
    fcp_p75_ms,
    ttfb_p75_ms,
    score,
    core_web_vitals_pass,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
