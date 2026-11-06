# RobotsAnalysisSchema

robots.txt analysis for the domain origin, plus sitemap totals.  The counters come from the sitemap-freshness store (#7206), not from this review — it lists the declared sitemaps but no longer fetches them. The per-file breakdown that used to live here moved to the Freshness page, which has the daily history to make it worth reading.  The conflict block below comes from the same store (#8305): the sitemap URLs the host\'s own robots.txt forbids. ``robots_conflicts_checked`` False means the overlap was not evaluated, never that it is clean, and ``robots_disallowed_count`` is ``None`` in that case.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched** | **boolean** |  | [optional] [default to false]
**http_status** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**bots** | [**Array&lt;RobotsBotSchema&gt;**](RobotsBotSchema.md) |  | [optional] [default to undefined]
**sitemaps** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**sitemaps_in_robots** | **boolean** |  | [optional] [default to false]
**sitemaps_loaded** | **number** |  | [optional] [default to 0]
**sitemaps_failed** | **number** |  | [optional] [default to 0]
**sitemap_urls_total** | **number** |  | [optional] [default to 0]
**sitemap_last_checked_at** | **string** |  | [optional] [default to undefined]
**sitemaps_oversized** | **number** |  | [optional] [default to 0]
**robots_conflicts_checked** | **boolean** |  | [optional] [default to false]
**robots_disallowed_count** | **number** |  | [optional] [default to undefined]
**robots_disallowed_samples** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**robots_bot_conflicts** | [**Array&lt;RobotsBotConflictSchema&gt;**](RobotsBotConflictSchema.md) |  | [optional] [default to undefined]
**sitemaps_disallowed** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**sitemaps_cross_host** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**off_host_url_count** | **number** |  | [optional] [default to 0]
**content_signals** | **{ [key: string]: string; }** |  | [optional] [default to undefined]

## Example

```typescript
import { RobotsAnalysisSchema } from 'flowhunt';

const instance: RobotsAnalysisSchema = {
    fetched,
    http_status,
    error,
    bots,
    sitemaps,
    sitemaps_in_robots,
    sitemaps_loaded,
    sitemaps_failed,
    sitemap_urls_total,
    sitemap_last_checked_at,
    sitemaps_oversized,
    robots_conflicts_checked,
    robots_disallowed_count,
    robots_disallowed_samples,
    robots_bot_conflicts,
    sitemaps_disallowed,
    sitemaps_cross_host,
    off_host_url_count,
    content_signals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
