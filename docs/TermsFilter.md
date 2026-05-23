# TermsFilter

Multi-value filter — emits an ES ``terms`` query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **string** |  | [optional] [default to OpEnum_Terms]
**values** | **Array&lt;any&gt;** | Set of allowed values (any-of) | [default to undefined]

## Example

```typescript
import { TermsFilter } from 'flowhunt';

const instance: TermsFilter = {
    op,
    values,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
