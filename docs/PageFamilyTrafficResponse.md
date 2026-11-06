# PageFamilyTrafficResponse

One page of the workspace\'s families, headed by canonical or x-default.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**families** | [**Array&lt;PageFamilyTrafficSchema&gt;**](PageFamilyTrafficSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [default to undefined]
**comparison_date_range** | [**PageFamilyDateRangeSchema**](PageFamilyDateRangeSchema.md) |  | [optional] [default to undefined]
**comparison_families** | [**Array&lt;PageFamilyTrafficSchema&gt;**](PageFamilyTrafficSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PageFamilyTrafficResponse } from 'flowhunt';

const instance: PageFamilyTrafficResponse = {
    families,
    total,
    limit,
    offset,
    date_range,
    comparison_date_range,
    comparison_families,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
