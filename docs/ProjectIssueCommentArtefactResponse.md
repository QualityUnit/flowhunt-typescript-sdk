# ProjectIssueCommentArtefactResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Artefact ID | [optional] [default to '']
**name** | **string** | File name | [optional] [default to '']
**relative_path** | **string** | Relative path in workspace | [optional] [default to '']
**s3_key** | **string** | S3 object key | [optional] [default to '']
**mime_type** | **string** | MIME type | [optional] [default to '']
**size** | **number** | File size in bytes | [optional] [default to 0]
**modified_at** | **string** | Last modified timestamp | [optional] [default to '']
**download_url** | **string** | Direct download URL | [optional] [default to '']

## Example

```typescript
import { ProjectIssueCommentArtefactResponse } from 'flowhunt';

const instance: ProjectIssueCommentArtefactResponse = {
    id,
    name,
    relative_path,
    s3_key,
    mime_type,
    size,
    modified_at,
    download_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
