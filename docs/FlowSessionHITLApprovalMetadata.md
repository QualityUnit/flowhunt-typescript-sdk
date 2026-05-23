# FlowSessionHITLApprovalMetadata

Metadata for HITL approval requested events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**hook_id** | **string** | Hook ID for resuming the hook | [default to undefined]
**hitl_id** | **string** | HITL request ID for correlation | [optional] [default to '']
**tool_name** | **string** | Name of the tool requiring approval | [default to undefined]
**tool_args** | **{ [key: string]: any; }** | Arguments the tool would be called with | [default to undefined]
**tool_description** | **string** | Description of the tool | [optional] [default to '']
**channel** | **string** | Notification channel type | [optional] [default to 'flowhunt']
**channel_config** | **{ [key: string]: any; }** | Channel-specific configuration | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionHITLApprovalMetadata } from 'flowhunt';

const instance: FlowSessionHITLApprovalMetadata = {
    hook_id,
    hitl_id,
    tool_name,
    tool_args,
    tool_description,
    channel,
    channel_config,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
