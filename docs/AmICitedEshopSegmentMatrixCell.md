# AmICitedEshopSegmentMatrixCell

One populated cell of the grid.  A combination nobody falls into is never a row in ``cells`` -- absent, not a zero -- so a reader must not fill one in on this response\'s behalf.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**row_segment** | **string** | This cell\&#39;s bucket on the &#x60;segment_by&#x60; axis. | [default to undefined]
**col_segment** | **string** | This cell\&#39;s bucket on the &#x60;split_by&#x60; axis. | [default to undefined]
**customers** | **number** |  | [default to undefined]
**monetary_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentMatrixCell } from 'flowhunt';

const instance: AmICitedEshopSegmentMatrixCell = {
    row_segment,
    col_segment,
    customers,
    monetary_micros,
    contribution_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
