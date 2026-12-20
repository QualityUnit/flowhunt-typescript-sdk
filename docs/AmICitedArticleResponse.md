# AmICitedArticleResponse

Single AmICited article, with CHAR codes mapped to readable labels.  ``content_md`` is the Markdown body loaded from S3; it is ``None`` in the list view (omitted for speed) and while the article is still generating.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**article_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**language** | **string** |  | [default to undefined]
**content_type** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**content_md** | **string** |  | [optional] [default to undefined]
**meta_description** | **string** |  | [optional] [default to undefined]
**featured_image_url** | **string** |  | [optional] [default to undefined]
**custom_instructions** | **string** |  | [optional] [default to undefined]
**error_message** | **string** |  | [optional] [default to undefined]
**geo_score** | **number** |  | [optional] [default to undefined]
**word_count** | **number** |  | [optional] [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**generation_settings** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**post_type** | [**AmICitedArticlePostType**](AmICitedArticlePostType.md) |  | [optional] [default to undefined]
**public_share_id** | **string** |  | [optional] [default to undefined]
**public_share_consent_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedArticleResponse } from 'flowhunt';

const instance: AmICitedArticleResponse = {
    article_id,
    domain_id,
    title,
    language,
    content_type,
    status,
    content_md,
    meta_description,
    featured_image_url,
    custom_instructions,
    error_message,
    geo_score,
    word_count,
    tag_id,
    generation_settings,
    post_type,
    public_share_id,
    public_share_consent_at,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
