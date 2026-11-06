# WorkspaceSearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**workspace_id** | **string** |  | [optional] [default to undefined]
**role** | [**Role**](Role.md) |  | [optional] [default to undefined]
**pagination** | [**Pagination**](Pagination.md) |  | [optional] [default to undefined]
**limit** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceSearchRequest } from 'flowhunt';

const instance: WorkspaceSearchRequest = {
    name,
    workspace_id,
    role,
    pagination,
    limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
