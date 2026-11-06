# StatusPageCreateRequest

Payload for creating a status page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**monitor_ids** | **Array&lt;string&gt;** |  | [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**is_published** | **boolean** |  | [optional] [default to false]
**show_history_days** | **number** | Deprecated; public status pages always show 24h and 90d charts. | [optional] [default to 90]

## Example

```typescript
import { StatusPageCreateRequest } from 'flowhunt';

const instance: StatusPageCreateRequest = {
    title,
    monitor_ids,
    domain_id,
    is_published,
    show_history_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
