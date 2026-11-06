# CmsPostTypeResponse

One content type the CMS stores, with its taxonomies.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**resource_type** | [**LinkResourceType**](LinkResourceType.md) |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to '']
**taxonomies** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CmsPostTypeResponse } from 'flowhunt';

const instance: CmsPostTypeResponse = {
    slug,
    name,
    resource_type,
    description,
    taxonomies,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
