# IssueScanDiscover

What robots.txt, the sitemaps and llms.txt said.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**robots_found** | **boolean** |  | [optional] [default to undefined]
**sitemaps_found** | **number** |  | [optional] [default to undefined]
**sitemaps_read** | **number** |  | [optional] [default to undefined]
**llms_txt_present** | **boolean** |  | [optional] [default to undefined]
**url_count** | **number** |  | [optional] [default to undefined]
**url_count_is_lower_bound** | **boolean** |  | [optional] [default to false]
**tree** | [**Array&lt;SitemapTreeNode&gt;**](SitemapTreeNode.md) |  | [optional] [default to undefined]
**other_url_count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { IssueScanDiscover } from 'flowhunt';

const instance: IssueScanDiscover = {
    robots_found,
    sitemaps_found,
    sitemaps_read,
    llms_txt_present,
    url_count,
    url_count_is_lower_bound,
    tree,
    other_url_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
