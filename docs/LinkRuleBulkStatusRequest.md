# LinkRuleBulkStatusRequest

Rule ids and the status to set on all of them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rule_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filter** | [**LinkRuleBulkFilter**](LinkRuleBulkFilter.md) |  | [optional] [default to undefined]
**status** | [**LinkRuleStatus**](LinkRuleStatus.md) |  | [default to undefined]

## Example

```typescript
import { LinkRuleBulkStatusRequest } from 'flowhunt';

const instance: LinkRuleBulkStatusRequest = {
    rule_ids,
    filter,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
