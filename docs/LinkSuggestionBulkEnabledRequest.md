# LinkSuggestionBulkEnabledRequest

Suggestion ids and the on/off switch to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestion_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filter** | [**LinkSuggestionBulkFilter**](LinkSuggestionBulkFilter.md) |  | [optional] [default to undefined]
**enabled** | **boolean** |  | [default to undefined]

## Example

```typescript
import { LinkSuggestionBulkEnabledRequest } from 'flowhunt';

const instance: LinkSuggestionBulkEnabledRequest = {
    suggestion_ids,
    filter,
    enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
