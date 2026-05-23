# FlowSessionFileAccessRequiredMetadata

Metadata for file access required events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**document_id** | **string** | ID of the document requiring access | [default to undefined]
**document_type** | **string** | Type of document (e.g., google_sheets) | [default to undefined]
**message** | **string** | User-facing message explaining why access is needed | [optional] [default to '']

## Example

```typescript
import { FlowSessionFileAccessRequiredMetadata } from 'flowhunt';

const instance: FlowSessionFileAccessRequiredMetadata = {
    document_id,
    document_type,
    message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
