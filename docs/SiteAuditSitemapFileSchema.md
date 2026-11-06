# SiteAuditSitemapFileSchema

Public progress of one discovered sitemap file.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**url_count** | **number** |  | [optional] [default to undefined]
**http_status** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**selected** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SiteAuditSitemapFileSchema } from 'flowhunt';

const instance: SiteAuditSitemapFileSchema = {
    url,
    status,
    url_count,
    http_status,
    error,
    selected,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
