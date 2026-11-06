# OptOutImportResponse

What an opt-out import did. ``invalid`` is capped, its count is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**opted_out** | **number** |  | [default to undefined]
**already** | **number** |  | [default to undefined]
**invalid** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**invalid_count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { OptOutImportResponse } from 'flowhunt';

const instance: OptOutImportResponse = {
    opted_out,
    already,
    invalid,
    invalid_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
