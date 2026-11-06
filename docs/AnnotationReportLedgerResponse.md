# AnnotationReportLedgerResponse

Represent one SQL-paginated immutable annotation ledger page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;AnnotationReportLedgerRowResponse&gt;**](AnnotationReportLedgerRowResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**page** | **number** |  | [default to undefined]
**page_size** | **number** |  | [default to undefined]

## Example

```typescript
import { AnnotationReportLedgerResponse } from 'flowhunt';

const instance: AnnotationReportLedgerResponse = {
    items,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
