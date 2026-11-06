# PositionMoverCauseResponse

One possible cause on one row: a correlated signal, not a verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**MoverCauseKind**](MoverCauseKind.md) |  | [default to undefined]
**changed_on** | **string** |  | [optional] [default to undefined]
**page** | **string** |  | [optional] [default to undefined]
**previous_page** | **string** |  | [optional] [default to undefined]
**annotation_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**category** | **string** |  | [optional] [default to undefined]
**change** | **number** |  | [optional] [default to undefined]
**count** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PositionMoverCauseResponse } from 'flowhunt';

const instance: PositionMoverCauseResponse = {
    kind,
    changed_on,
    page,
    previous_page,
    annotation_id,
    title,
    category,
    change,
    count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
