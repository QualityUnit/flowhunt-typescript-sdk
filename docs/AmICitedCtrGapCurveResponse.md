# AmICitedCtrGapCurveResponse

Which fit the expectations came from, and whether there was one at all.  `fitted` false is a real answer — a workspace whose curve has never been fitted, or whose weekly refit has not run inside the lookback window. The report renders it as such rather than substituting a published average, which is the comparison it exists to reject.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fitted** | **boolean** |  | [default to undefined]
**fitted_date** | **string** |  | [optional] [default to undefined]
**grain** | **string** |  | [default to undefined]
**points** | [**Array&lt;AmICitedCtrGapCurvePointResponse&gt;**](AmICitedCtrGapCurvePointResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCtrGapCurveResponse } from 'flowhunt';

const instance: AmICitedCtrGapCurveResponse = {
    fitted,
    fitted_date,
    grain,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
