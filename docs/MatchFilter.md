# MatchFilter

Full-text match filter — emits an ES ``match`` query.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **string** |  | [optional] [default to OpEnum_Match]
**value** | **string** |  | [default to undefined]
**fuzzy** | **boolean** | When true, emits &#x60;&#x60;fuzziness: AUTO&#x60;&#x60; for typo-tolerant matching. | [optional] [default to true]

## Example

```typescript
import { MatchFilter } from 'flowhunt';

const instance: MatchFilter = {
    op,
    value,
    fuzzy,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
