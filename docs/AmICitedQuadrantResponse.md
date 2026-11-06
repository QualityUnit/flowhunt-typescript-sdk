# AmICitedQuadrantResponse

The quadrant\'s points, its split, and what both mean.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQuadrantDateRangeResponse**](AmICitedQuadrantDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedQuadrantDateRangeResponse**](AmICitedQuadrantDateRangeResponse.md) |  | [optional] [default to undefined]
**scope** | **string** |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**grains** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**axes** | [**AmICitedQuadrantAxesResponse**](AmICitedQuadrantAxesResponse.md) |  | [default to undefined]
**split** | [**AmICitedQuadrantSplitResponse**](AmICitedQuadrantSplitResponse.md) |  | [optional] [default to undefined]
**min_points_for_split** | **number** |  | [default to undefined]
**points** | [**Array&lt;AmICitedQuadrantPointResponse&gt;**](AmICitedQuadrantPointResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**sampled** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedQuadrantResponse } from 'flowhunt';

const instance: AmICitedQuadrantResponse = {
    date_range,
    comparison_date_range,
    scope,
    platforms,
    grains,
    axes,
    split,
    min_points_for_split,
    points,
    total,
    sampled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
