# HITLRespondRequest

Request body for HITL tool approval response.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hitl_id** | **string** | HITL request ID | [default to undefined]
**approved** | **boolean** | Whether the tool call is approved | [default to undefined]
**approve_future** | **boolean** | Permanently approve this tool for the project | [optional] [default to false]
**rejection_reason** | **string** | Reason for rejection | [optional] [default to '']

## Example

```typescript
import { HITLRespondRequest } from 'flowhunt';

const instance: HITLRespondRequest = {
    hitl_id,
    approved,
    approve_future,
    rejection_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
