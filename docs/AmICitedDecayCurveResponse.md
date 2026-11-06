# AmICitedDecayCurveResponse

Which curve snapshot the expectations came from.  One snapshot, applied to both periods. ``fitted`` false means this workspace has no fitted curve at all, so the split is demand against the total rate change and both ``position`` and ``ctr`` are nought at site level — never a published CTR-by-position average, which is the exact comparison the fitted curve exists to replace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fitted** | **boolean** |  | [default to undefined]
**fitted_date** | **string** |  | [optional] [default to undefined]
**grain** | [**CtrCurveGrain**](CtrCurveGrain.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedDecayCurveResponse } from 'flowhunt';

const instance: AmICitedDecayCurveResponse = {
    fitted,
    fitted_date,
    grain,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
