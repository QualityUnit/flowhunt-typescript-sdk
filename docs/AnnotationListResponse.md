# AnnotationListResponse

Paginated management list.  The page key is ``items``, matching the outcome-ledger envelope, so both paginated endpoints in this feature share one shape. (The chart overlay is deliberately different: it is not paginated and names its array ``annotations``.)

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;AnnotationSummaryResponse&gt;**](AnnotationSummaryResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**page** | **number** |  | [default to undefined]
**page_size** | **number** |  | [default to undefined]

## Example

```typescript
import { AnnotationListResponse } from 'flowhunt';

const instance: AnnotationListResponse = {
    items,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
