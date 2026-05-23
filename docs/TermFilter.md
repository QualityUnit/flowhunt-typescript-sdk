# TermFilter

Exact-match filter — emits an ES ``term`` query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **string** |  | [optional] [default to OpEnum_Term]
**value** | **any** |  | [default to undefined]

## Example

```typescript
import { TermFilter } from 'flowhunt';

const instance: TermFilter = {
    op,
    value,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
