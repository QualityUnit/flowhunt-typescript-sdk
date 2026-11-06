# AmICitedAuthorityCorrelationCellResponse

One heatmap cell: how many hosts fell in this pair of bands.  `band_x` is always a position band and `band_y` the metric\'s, so both heatmaps share an x axis and can be read against each other.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**band_x** | **string** |  | [default to undefined]
**band_y** | **string** |  | [default to undefined]
**pairs** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAuthorityCorrelationCellResponse } from 'flowhunt';

const instance: AmICitedAuthorityCorrelationCellResponse = {
    band_x,
    band_y,
    pairs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
