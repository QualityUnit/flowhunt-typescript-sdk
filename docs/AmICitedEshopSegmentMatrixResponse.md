# AmICitedEshopSegmentMatrixResponse

The cross-tab of one axis against another, over the report\'s window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cells** | [**Array&lt;AmICitedEshopSegmentMatrixCell&gt;**](AmICitedEshopSegmentMatrixCell.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**segment_by** | **string** | The row axis -- the same value the &#x60;segment_by&#x60; query parameter accepts, echoed back rather than assumed by the page. | [default to undefined]
**split_by** | **string** | The column axis crossed against &#x60;segment_by&#x60;. | [default to undefined]
**row_axis_title** | **string** | &#x60;segment_by&#x60;\&#39;s short name, for the header. | [default to undefined]
**row_axis_question** | **string** | The question &#x60;segment_by&#x60; answers. | [default to undefined]
**col_axis_title** | **string** | &#x60;split_by&#x60;\&#39;s short name, for the header. | [default to undefined]
**col_axis_question** | **string** | The question &#x60;split_by&#x60; answers. | [default to undefined]
**row_axis_folded** | **boolean** | True when &#x60;segment_by&#x60; held more than the 12 largest buckets by revenue and the remainder was folded into an &#x60;other&#x60; row on this axis. A folded &#x60;other&#x60; bucket is not drillable to a customer list, the same as the single-axis dynamic cap. | [default to undefined]
**col_axis_folded** | **boolean** | The same folding flag as &#x60;row_axis_folded&#x60;, for &#x60;split_by&#x60;. | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentMatrixResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentMatrixResponse = {
    cells,
    currency_code,
    segment_by,
    split_by,
    row_axis_title,
    row_axis_question,
    col_axis_title,
    col_axis_question,
    row_axis_folded,
    col_axis_folded,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
