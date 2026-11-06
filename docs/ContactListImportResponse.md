# ContactListImportResponse

What a list import created. ``invalid`` is capped, its count is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**list_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**added** | **number** |  | [default to undefined]
**unsubscribed** | **number** |  | [default to undefined]
**invalid** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**invalid_count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { ContactListImportResponse } from 'flowhunt';

const instance: ContactListImportResponse = {
    list_id,
    name,
    added,
    unsubscribed,
    invalid,
    invalid_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
