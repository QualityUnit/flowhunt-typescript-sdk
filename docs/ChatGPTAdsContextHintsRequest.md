# ChatGPTAdsContextHintsRequest

The context hints an ad group should end up with.  The API replaces the whole array, so this is the complete desired list — adding, editing and removing a hint are all the same request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**context_hints** | **Array&lt;string&gt;** | Targeting intent phrases, at most 2000. Send the full list; omitting an existing hint removes it. | [default to undefined]

## Example

```typescript
import { ChatGPTAdsContextHintsRequest } from 'flowhunt';

const instance: ChatGPTAdsContextHintsRequest = {
    context_hints,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
