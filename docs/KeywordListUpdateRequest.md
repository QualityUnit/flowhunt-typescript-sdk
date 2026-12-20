# KeywordListUpdateRequest

Fields to change on a list; at least one must be set.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**is_shared** | **boolean** |  | [optional] [default to undefined]
**is_starred** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordListUpdateRequest } from 'flowhunt';

const instance: KeywordListUpdateRequest = {
    workspace_id,
    domain_id,
    name,
    is_shared,
    is_starred,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
