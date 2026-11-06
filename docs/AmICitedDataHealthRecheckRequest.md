# AmICitedDataHealthRecheckRequest

Re-run stale or missing checks within one inclusive date window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** | Workspace scope | [default to undefined]
**domain_id** | **string** | Domain scope | [default to undefined]
**start_date** | **string** | First day of the window | [default to undefined]
**end_date** | **string** | Last day of the window, inclusive | [default to undefined]

## Example

```typescript
import { AmICitedDataHealthRecheckRequest } from 'flowhunt';

const instance: AmICitedDataHealthRecheckRequest = {
    workspace_id,
    domain_id,
    start_date,
    end_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
