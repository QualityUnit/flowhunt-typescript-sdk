# SiteHealthSitemapSchema

What the sitemap(s) said, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url_count** | **number** |  | [optional] [default to 0]
**url_count_is_lower_bound** | **boolean** |  | [optional] [default to false]
**sections** | [**Array&lt;SiteHealthSitemapSectionSchema&gt;**](SiteHealthSitemapSectionSchema.md) |  | [default to undefined]
**newest_lastmod** | **string** |  | [optional] [default to undefined]
**files_fetched** | **number** |  | [optional] [default to 0]
**files_failed** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { SiteHealthSitemapSchema } from 'flowhunt';

const instance: SiteHealthSitemapSchema = {
    url_count,
    url_count_is_lower_bound,
    sections,
    newest_lastmod,
    files_fetched,
    files_failed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
