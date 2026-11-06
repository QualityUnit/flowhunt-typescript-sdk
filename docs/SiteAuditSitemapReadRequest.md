# SiteAuditSitemapReadRequest

Read only discovered sitemap files, or retry their failed reads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sitemap_urls** | **Array&lt;string&gt;** |  | [default to undefined]
**retry_failed** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SiteAuditSitemapReadRequest } from 'flowhunt';

const instance: SiteAuditSitemapReadRequest = {
    sitemap_urls,
    retry_failed,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
