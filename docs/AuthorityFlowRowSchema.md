# AuthorityFlowRowSchema

A page other sites link to and the priority pages it misses.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**referring_domains** | **number** |  | [default to undefined]
**missing** | [**Array&lt;FlowTargetSchema&gt;**](FlowTargetSchema.md) |  | [default to undefined]

## Example

```typescript
import { AuthorityFlowRowSchema } from 'flowhunt';

const instance: AuthorityFlowRowSchema = {
    source_url,
    referring_domains,
    missing,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
