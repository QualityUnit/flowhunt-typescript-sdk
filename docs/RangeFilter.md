# RangeFilter

Bounded range filter — emits an ES ``range`` query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **string** |  | [optional] [default to OpEnum_Range]
**gte** | [****](.md) |  | [optional] [default to undefined]
**lte** | [****](.md) |  | [optional] [default to undefined]

## Example

```typescript
import { RangeFilter } from 'flowhunt';

const instance: RangeFilter = {
    op,
    gte,
    lte,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
