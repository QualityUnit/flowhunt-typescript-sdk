# LinkRuleListResponse

One page of rules.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rules** | [**Array&lt;LinkRuleSchema&gt;**](LinkRuleSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { LinkRuleListResponse } from 'flowhunt';

const instance: LinkRuleListResponse = {
    rules,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
