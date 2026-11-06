# LinkRuleBulkPriorityRequest

Rule ids and the priority to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] [default to undefined]
**priority** | **number** |  | [default to undefined]

## Example

```typescript
import { LinkRuleBulkPriorityRequest } from 'flowhunt';

const instance: LinkRuleBulkPriorityRequest = {
    rule_ids,
    filter,
    priority,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
