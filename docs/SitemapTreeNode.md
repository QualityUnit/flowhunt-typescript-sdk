# SitemapTreeNode

One section of the sitemap, keyed by its path prefix.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**path** | **string** |  | [default to undefined]
**url_count** | **number** |  | [default to undefined]
**children** | [**Array&lt;SitemapTreeNode&gt;**](SitemapTreeNode.md) |  | [optional] [default to undefined]

## Example

```typescript
import { SitemapTreeNode } from 'flowhunt';

const instance: SitemapTreeNode = {
    path,
    url_count,
    children,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
