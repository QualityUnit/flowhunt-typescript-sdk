# AnnotationReportDailyPointResponse

Represent one evaluator-persisted daily metric observation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**value** | [**Value3**](Value3.md) |  | [default to undefined]
**reference_value** | [**ReferenceValue**](ReferenceValue.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationReportDailyPointResponse } from 'flowhunt';

const instance: AnnotationReportDailyPointResponse = {
    date,
    value,
    reference_value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
