# CmsContentCreateRequest

A new page or post for the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**post_type** | **string** | A post type slug from &#x60;cms_list_post_types&#x60;, e.g. post or page. | [default to undefined]
**title** | **string** | The title. | [default to undefined]
**body_markdown** | **string** | The body in markdown; images in it are uploaded to the CMS. | [default to undefined]
**slug** | **string** |  | [optional] [default to undefined]
**excerpt** | **string** |  | [optional] [default to undefined]
**cover_image_url** | **string** |  | [optional] [default to undefined]
**cover_image_alt** | **string** |  | [optional] [default to undefined]
**tags** | **Array&lt;string&gt;** | Existing tag names. | [optional] [default to undefined]
**categories** | **Array&lt;string&gt;** | Existing category names. | [optional] [default to undefined]
**status** | **string** | draft (default) or publish. Publish only when the user asked. | [optional] [default to StatusEnum_Draft]

## Example

```typescript
import { CmsContentCreateRequest } from 'flowhunt';

const instance: CmsContentCreateRequest = {
    post_type,
    title,
    body_markdown,
    slug,
    excerpt,
    cover_image_url,
    cover_image_alt,
    tags,
    categories,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
