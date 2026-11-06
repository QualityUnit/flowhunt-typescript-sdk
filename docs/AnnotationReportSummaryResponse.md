# AnnotationReportSummaryResponse

Represent global outcome counts and the server-owned success explanation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**met** | **number** |  | [default to undefined]
**missed** | **number** |  | [default to undefined]
**inconclusive** | **number** |  | [default to undefined]
**due** | **number** |  | [default to undefined]
**pending** | **number** |  | [default to undefined]
**manually_overridden** | **number** |  | [default to undefined]
**annotations_in_range** | **number** |  | [default to undefined]
**annotations_without_expectations** | **number** |  | [default to undefined]
**next_evaluate_on** | **string** |  | [default to undefined]
**resolved_denominator** | **number** |  | [default to undefined]
**success_rate** | **number** |  | [default to undefined]
**calculation_note** | **string** |  | [default to undefined]

## Example

```typescript
import { AnnotationReportSummaryResponse } from 'flowhunt';

const instance: AnnotationReportSummaryResponse = {
    met,
    missed,
    inconclusive,
    due,
    pending,
    manually_overridden,
    annotations_in_range,
    annotations_without_expectations,
    next_evaluate_on,
    resolved_denominator,
    success_rate,
    calculation_note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
