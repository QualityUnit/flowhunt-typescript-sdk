# ProjectIssueCommentResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**comment_id** | **string** | Comment ID | [default to undefined]
**author** | **string** | Author name | [default to undefined]
**text** | **string** | Comment text | [default to undefined]
**created_at** | **string** | Created at | [default to undefined]
**artefacts** | [**Array&lt;ProjectIssueCommentArtefactResponse&gt;**](ProjectIssueCommentArtefactResponse.md) | Artefacts attached to this comment | [optional] [default to undefined]
**comment_type** | **string** |  | [optional] [default to undefined]
**metadata** | **{ [key: string]: any; }** | Structured metadata for specialized comment types. | [optional] [default to undefined]

## Example

```typescript
import { ProjectIssueCommentResponse } from 'flowhunt';

const instance: ProjectIssueCommentResponse = {
    comment_id,
    author,
    text,
    created_at,
    artefacts,
    comment_type,
    metadata,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
