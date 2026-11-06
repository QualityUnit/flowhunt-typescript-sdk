# AmICitedInboxEntryResponse

One persistent, domain-scoped notification.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entry_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [optional] [default to undefined]
**kind** | [**InboxKind**](InboxKind.md) |  | [default to undefined]
**status** | [**InboxStatus**](InboxStatus.md) |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**body** | **string** |  | [default to undefined]
**deep_link** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedInboxEntryResponse } from 'flowhunt';

const instance: AmICitedInboxEntryResponse = {
    entry_id,
    domain_id,
    domain_name,
    kind,
    status,
    title,
    body,
    deep_link,
    created_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
