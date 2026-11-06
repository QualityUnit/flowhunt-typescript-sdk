# AmICitedArticleUpdateRequest

Request body for an editor save — every field is optional.  The editor patches whichever fields changed (title / Markdown body / SEO meta / lifecycle status); the body is written to S3 server-side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [optional] [default to undefined]
**content_md** | **string** |  | [optional] [default to undefined]
**meta_description** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedArticleUpdateRequest } from 'flowhunt';

const instance: AmICitedArticleUpdateRequest = {
    title,
    content_md,
    meta_description,
    status,
    tag_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
