# AmICitedEshopProductPriceSeriesResponse

Every product\'s achieved price, day by day, over a window.  Flat rather than grouped by product: the client slices it once for the whole table, and a nested shape would repeat every product key as an object header for a handful of points.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**points** | [**Array&lt;AmICitedEshopProductPricePointResponse&gt;**](AmICitedEshopProductPricePointResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductPriceSeriesResponse } from 'flowhunt';

const instance: AmICitedEshopProductPriceSeriesResponse = {
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
