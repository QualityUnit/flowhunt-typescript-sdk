# FlowValidateRequest

Request to validate an entire V3 flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**nodes** | [**Array&lt;FlowNode&gt;**](FlowNode.md) | List of nodes to validate (max 1000) | [default to undefined]
**workspace_id** | **string** |  | [optional] [default to undefined]
**branch** | **string** | Branch used when resolving nested flow references | [optional] [default to 'D']

## Example

```typescript
import { FlowValidateRequest } from 'flowhunt';

const instance: FlowValidateRequest = {
    nodes,
    workspace_id,
    branch,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
