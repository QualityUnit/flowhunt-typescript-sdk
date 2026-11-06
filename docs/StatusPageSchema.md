# StatusPageSchema

Authenticated status-page row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status_page_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [default to undefined]
**slug** | **string** |  | [default to undefined]
**monitor_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**is_published** | **boolean** |  | [default to undefined]
**show_history_days** | **number** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { StatusPageSchema } from 'flowhunt';

const instance: StatusPageSchema = {
    status_page_id,
    domain_id,
    title,
    slug,
    monitor_ids,
    is_published,
    show_history_days,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
