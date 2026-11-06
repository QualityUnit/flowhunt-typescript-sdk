# SiteAuditParamsSchema

The settings a run was confirmed with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_per_second** | **number** |  | [default to undefined]
**concurrency** | **number** |  | [default to undefined]
**max_urls** | **number** |  | [default to undefined]
**max_duration_minutes** | **number** |  | [default to undefined]
**request_timeout_seconds** | **number** |  | [default to undefined]
**stop_error_rate** | **number** |  | [default to undefined]
**include_external_links** | **boolean** |  | [default to undefined]
**include_url_patterns** | **Array&lt;string&gt;** |  | [default to undefined]
**exclude_url_patterns** | **Array&lt;string&gt;** |  | [default to undefined]
**repeat_every_days** | **number** |  | [optional] [default to undefined]
**sitemap_discovery_id** | **string** |  | [optional] [default to undefined]
**sitemap_urls** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditParamsSchema } from 'flowhunt';

const instance: SiteAuditParamsSchema = {
    requests_per_second,
    concurrency,
    max_urls,
    max_duration_minutes,
    request_timeout_seconds,
    stop_error_rate,
    include_external_links,
    include_url_patterns,
    exclude_url_patterns,
    repeat_every_days,
    sitemap_discovery_id,
    sitemap_urls,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
