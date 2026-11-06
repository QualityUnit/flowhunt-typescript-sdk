# AmICitedPublicArticleResponse

Publicly-shared article view (no workspace/domain/session fields).  Only fields safe to expose to unauthenticated readers are included: the title, meta description, Markdown body, language, updated-at stamp, and the tracked prompts the article was generated from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**language** | **string** |  | [default to undefined]
**content_md** | **string** |  | [optional] [default to undefined]
**meta_description** | **string** |  | [optional] [default to undefined]
**featured_image_url** | **string** |  | [optional] [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**prompts** | [**Array&lt;AmICitedPublicArticlePrompt&gt;**](AmICitedPublicArticlePrompt.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPublicArticleResponse } from 'flowhunt';

const instance: AmICitedPublicArticleResponse = {
    title,
    language,
    content_md,
    meta_description,
    featured_image_url,
    domain,
    updated_at,
    prompts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
