# SiteHealthReportSchema

The whole scored report, as the poll endpoint returns it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score** | **number** |  | [optional] [default to undefined]
**pillars** | [**Array&lt;SiteHealthPillarScoreSchema&gt;**](SiteHealthPillarScoreSchema.md) |  | [default to undefined]
**checks** | [**Array&lt;SiteHealthCheckSchema&gt;**](SiteHealthCheckSchema.md) |  | [default to undefined]
**pages** | [**Array&lt;SiteHealthPageSchema&gt;**](SiteHealthPageSchema.md) |  | [default to undefined]
**robots** | [**SiteHealthRobotsSchema**](SiteHealthRobotsSchema.md) |  | [optional] [default to undefined]
**sitemap** | [**SiteHealthSitemapSchema**](SiteHealthSitemapSchema.md) |  | [optional] [default to undefined]
**llms_txt** | [**SiteHealthLlmsTxtSchema**](SiteHealthLlmsTxtSchema.md) |  | [optional] [default to undefined]
**crux** | [**SiteHealthCruxSchema**](SiteHealthCruxSchema.md) |  | [optional] [default to undefined]
**fixes** | [**Array&lt;SiteHealthFixSchema&gt;**](SiteHealthFixSchema.md) |  | [default to undefined]
**sampled_count** | **number** |  | [optional] [default to 0]
**duration_ms** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteHealthReportSchema } from 'flowhunt';

const instance: SiteHealthReportSchema = {
    score,
    pillars,
    checks,
    pages,
    robots,
    sitemap,
    llms_txt,
    crux,
    fixes,
    sampled_count,
    duration_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
