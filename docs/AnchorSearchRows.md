# AnchorSearchRows

Requested result page with its full materialized row count.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 25]
**items** | [**Array&lt;AnchorSearchRow&gt;**](AnchorSearchRow.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchRows } from 'flowhunt';

const instance: AnchorSearchRows = {
    total,
    page,
    page_size,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
