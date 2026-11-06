# TranslationGapsResponse

One page of families, ranked by the head\'s organic clicks, most first.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**gaps** | [**Array&lt;TranslationGapSchema&gt;**](TranslationGapSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [default to undefined]
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] [default to undefined]
**comparison_gaps** | [**Array&lt;TranslationGapSchema&gt;**](TranslationGapSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { TranslationGapsResponse } from 'flowhunt';

const instance: TranslationGapsResponse = {
    gaps,
    total,
    limit,
    offset,
    date_range,
    comparison_date_range,
    comparison_gaps,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
