# AmICitedArticleGenerateRequest

Request body to generate an AmICited article from a domain\'s prompts.  The article is drafted from the domain\'s tracked AmICited prompts; the selected settings here are snapshotted into the article\'s ``generation_settings`` JSON.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**content_type** | **string** | Content-shape label (e.g. \&#39;blog\&#39;, \&#39;listicle\&#39;, \&#39;comparison\&#39;) | [optional] [default to 'blog']
**language** | **string** | Output language as an ISO code (e.g. \&#39;en\&#39;, \&#39;pt-br\&#39;) | [optional] [default to 'en']
**prompt_ids** | **Array&lt;string&gt;** | Tracked prompt IDs the article is generated from (1-5) | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**custom_instructions** | **string** |  | [optional] [default to undefined]
**flow_id** | **string** |  | [optional] [default to undefined]
**post_type_id** | **string** |  | [optional] [default to undefined]
**content_score_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedArticleGenerateRequest } from 'flowhunt';

const instance: AmICitedArticleGenerateRequest = {
    domain_id,
    content_type,
    language,
    prompt_ids,
    tag_id,
    custom_instructions,
    flow_id,
    post_type_id,
    content_score_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
