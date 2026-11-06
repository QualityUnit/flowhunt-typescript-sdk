# SiteAuditQuoteRequest

What the user wants scanned and how gently; priced before anything runs.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**requests_per_second** | **number** | How many page fetches per second the scan sends to the site. | [optional] [default to 2.0]
**concurrency** | **number** | How many fetches may be in flight at once. | [optional] [default to 2]
**max_urls** | **number** | Stop after this many URLs; the plan may lower it further. | [optional] [default to 10000]
**max_duration_minutes** | **number** | Stop after this long, whatever is left. | [optional] [default to 720]
**request_timeout_seconds** | **number** | Give up on one page after this long and count it failed. | [optional] [default to 20]
**stop_error_rate** | **number** | Stop when this share of recent fetches fail (timeouts, 5xx), so a site that is down is not charged for. | [optional] [default to 0.5]
**include_external_links** | **boolean** | Store links pointing to other sites as well. | [optional] [default to true]
**include_url_patterns** | **Array&lt;string&gt;** | Regular expressions; when given, only URLs matching one are scanned. | [optional] [default to undefined]
**exclude_url_patterns** | **Array&lt;string&gt;** | Regular expressions; a URL matching any of them is skipped. | [optional] [default to undefined]
**repeat_every_days** | **number** |  | [optional] [default to undefined]
**scheduled_for** | **string** |  | [optional] [default to undefined]
**run_now_source_id** | **string** |  | [optional] [default to undefined]
**sitemap_discovery_id** | **string** |  | [optional] [default to undefined]
**sitemap_urls** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditQuoteRequest } from 'flowhunt';

const instance: SiteAuditQuoteRequest = {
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
    scheduled_for,
    run_now_source_id,
    sitemap_discovery_id,
    sitemap_urls,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
