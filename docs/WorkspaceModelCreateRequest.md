# WorkspaceModelCreateRequest

Payload to create a workspace model (``config`` is an ordered model list).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**config** | [**Array&lt;WorkspaceModelConfigEntry&gt;**](WorkspaceModelConfigEntry.md) |  | [default to undefined]
**is_default** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { WorkspaceModelCreateRequest } from 'flowhunt';

const instance: WorkspaceModelCreateRequest = {
    name,
    config,
    is_default,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
