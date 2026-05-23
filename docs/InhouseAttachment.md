# InhouseAttachment

Attachment whose bytes live in our S3 delivery bucket.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**file_name** | **string** | File name | [default to undefined]
**file_type** | **string** | File type | [default to undefined]
**file_id** | **string** | Session-local identifier | [default to undefined]
**type** | [**DocumentType**](DocumentType.md) | Document type | [default to undefined]
**source** | **string** |  | [optional] [default to SourceEnum_Inhouse]

## Example

```typescript
import { InhouseAttachment } from 'flowhunt';

const instance: InhouseAttachment = {
    file_name,
    file_type,
    file_id,
    type,
    source,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
