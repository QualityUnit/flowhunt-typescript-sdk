# AmICitedCtrGapResponse

One page of CTR-gap rows, ordered by the clicks the gap is costing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCtrGapDateRangeResponse**](AmICitedCtrGapDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedCtrGapDateRangeResponse**](AmICitedCtrGapDateRangeResponse.md) |  | [optional] [default to undefined]
**altitude** | **string** |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**band** | [**AmICitedCtrGapBandResponse**](AmICitedCtrGapBandResponse.md) |  | [default to undefined]
**curve** | [**AmICitedCtrGapCurveResponse**](AmICitedCtrGapCurveResponse.md) |  | [default to undefined]
**serp_features_unknown** | **boolean** |  | [default to undefined]
**items** | [**Array&lt;AmICitedCtrGapRowResponse&gt;**](AmICitedCtrGapRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedCtrGapResponse } from 'flowhunt';

const instance: AmICitedCtrGapResponse = {
    date_range,
    comparison_date_range,
    altitude,
    platforms,
    band,
    curve,
    serp_features_unknown,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
