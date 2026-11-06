# PositionMoverCausesResponse

Possible causes for the rows of one movers read (#9030).  ``rows`` holds only rows with at least one cause, keyed by the same ``entity`` the movers read returns. ``window`` spans both periods: every signal inside it is listed, and none outside it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**grain** | [**PositionMoverGrain**](PositionMoverGrain.md) |  | [default to undefined]
**window** | [**PositionMoversDateRangeResponse**](PositionMoversDateRangeResponse.md) |  | [default to undefined]
**rows** | [**Array&lt;PositionMoverCausesRowResponse&gt;**](PositionMoverCausesRowResponse.md) |  | [optional] [default to undefined]
**context** | [**Array&lt;PositionMoverContextEventResponse&gt;**](PositionMoverContextEventResponse.md) |  | [optional] [default to undefined]
**warnings** | [**Array&lt;MoverCauseWarning&gt;**](MoverCauseWarning.md) |  | [optional] [default to undefined]
**keyword_pages_included** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { PositionMoverCausesResponse } from 'flowhunt';

const instance: PositionMoverCausesResponse = {
    grain,
    window,
    rows,
    context,
    warnings,
    keyword_pages_included,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
