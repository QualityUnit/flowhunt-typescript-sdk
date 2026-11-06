# CmsContentListRequest

List one page of a content type from the connected CMS.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) | What to list: page, article (post), product or collection. | [default to undefined]
**cursor** | **string** |  | [optional] [default to undefined]
**limit** | **number** | Ids per page, 1 to 50. | [optional] [default to 20]

## Example

```typescript
import { CmsContentListRequest } from 'flowhunt';

const instance: CmsContentListRequest = {
    content_type,
    cursor,
    limit,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
