# SiteAuditSitemapDiscoveryResponse

Tenant-scoped inventory and progress without crawl headers or cache data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**discovery_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**source_urls** | **Array&lt;string&gt;** |  | [default to undefined]
**files** | [**Array&lt;SiteAuditSitemapFileSchema&gt;**](SiteAuditSitemapFileSchema.md) |  | [default to undefined]
**url_total** | **number** |  | [default to undefined]
**files_total** | **number** |  | [default to undefined]
**files_checked** | **number** |  | [default to undefined]
**files_failed** | **number** |  | [default to undefined]
**current_sitemap_url** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**truncated** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SiteAuditSitemapDiscoveryResponse } from 'flowhunt';

const instance: SiteAuditSitemapDiscoveryResponse = {
    discovery_id,
    status,
    source_urls,
    files,
    url_total,
    files_total,
    files_checked,
    files_failed,
    current_sitemap_url,
    created_at,
    updated_at,
    expires_at,
    error,
    truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
