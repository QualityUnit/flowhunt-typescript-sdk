# StatusPageUpdateRequest

Payload for updating a status page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [optional] [default to undefined]
**monitor_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**is_published** | **boolean** |  | [optional] [default to undefined]
**show_history_days** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { StatusPageUpdateRequest } from 'flowhunt';

const instance: StatusPageUpdateRequest = {
    title,
    monitor_ids,
    domain_id,
    is_published,
    show_history_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
