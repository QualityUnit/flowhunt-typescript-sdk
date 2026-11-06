# AmICitedWaterfallPeriodResponse

One side of the comparison: its window, its totals and what it covers.  ``first_date`` / ``last_date`` are the dates warehouse rows actually cover, so the warnings above can name the date the data stops at rather than only that it does. Both are null for a period with no rows.  ``days_with_data`` is deliberately absent: it exists to decide :class:`WaterfallWarning`, which is the answer, and a coverage count with no reader is a field that drifts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **string** |  | [default to undefined]
**end** | **string** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**first_date** | **string** |  | [optional] [default to undefined]
**last_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedWaterfallPeriodResponse } from 'flowhunt';

const instance: AmICitedWaterfallPeriodResponse = {
    start,
    end,
    clicks,
    impressions,
    first_date,
    last_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
