# LinkRuleBulkIdsRequest

Rule ids a mass action applies to, or a filter meaning every rule it matches. Exactly one of the two must be given.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkRuleBulkIdsRequest } from 'flowhunt';

const instance: LinkRuleBulkIdsRequest = {
    rule_ids,
    filter,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
