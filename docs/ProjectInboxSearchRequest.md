# ProjectInboxSearchRequest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**unread_only** | **boolean** | Convenience flag — overrides status when true to return only unread entries. | [optional] [default to false]
**limit** | **number** |  | [optional] [default to undefined]
**pagination** | [**Pagination**](Pagination.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ProjectInboxSearchRequest } from 'flowhunt';

const instance: ProjectInboxSearchRequest = {
    kind,
    status,
    unread_only,
    limit,
    pagination,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
