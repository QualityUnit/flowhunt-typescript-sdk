# FlowSessionAttachmentMetadata


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_id** | **string** | File ID | [default to undefined]
**file_name** | **string** | File name | [default to undefined]
**file_type** | **string** |  | [optional] [default to undefined]
**document_type** | [**DocumentType**](DocumentType.md) |  | [optional] [default to undefined]
**_private** | **boolean** | Stored in the private bucket | [optional] [default to false]

## Example

```typescript
import { FlowSessionAttachmentMetadata } from 'flowhunt';

const instance: FlowSessionAttachmentMetadata = {
    file_id,
    file_name,
    file_type,
    document_type,
    _private,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
