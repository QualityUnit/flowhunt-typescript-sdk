# SiteHealthCruxSchema

Chrome UX Report field data for the target, at whatever coverage was available (``coverage`` is ``\"origin\"`` or ``\"none\"``).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage** | **string** |  | [default to undefined]
**ttfb_p75_ms** | **number** |  | [optional] [default to undefined]
**lcp_p75_ms** | **number** |  | [optional] [default to undefined]
**inp_p75_ms** | **number** |  | [optional] [default to undefined]
**fcp_p75_ms** | **number** |  | [optional] [default to undefined]
**cls_p75** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteHealthCruxSchema } from 'flowhunt';

const instance: SiteHealthCruxSchema = {
    coverage,
    ttfb_p75_ms,
    lcp_p75_ms,
    inp_p75_ms,
    fcp_p75_ms,
    cls_p75,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
