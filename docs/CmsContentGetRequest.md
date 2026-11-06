# CmsContentGetRequest

Read one piece of content from the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) | The type of the item: page, article, product or collection. | [default to undefined]
**external_id** | **string** | The id from &#x60;cms_list_content&#x60;. | [default to undefined]

## Example

```typescript
import { CmsContentGetRequest } from 'flowhunt';

const instance: CmsContentGetRequest = {
    content_type,
    external_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
