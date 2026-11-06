# LinkRuleBulkLocaleRequest

Rule ids and the locale to set on all of them; null means any language.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] [default to undefined]
**locale** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkRuleBulkLocaleRequest } from 'flowhunt';

const instance: LinkRuleBulkLocaleRequest = {
    rule_ids,
    filter,
    locale,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
