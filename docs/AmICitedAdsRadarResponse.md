# AmICitedAdsRadarResponse

The Ads radar report for one tracked domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**range** | [**AmICitedMetricsRange**](AmICitedMetricsRange.md) |  | [default to undefined]
**totals** | [**AmICitedAdsRadarTotals**](AmICitedAdsRadarTotals.md) |  | [default to undefined]
**previous** | [**AmICitedAdsRadarTotals**](AmICitedAdsRadarTotals.md) |  | [default to undefined]
**per_day** | [**Array&lt;AmICitedAdsRadarDay&gt;**](AmICitedAdsRadarDay.md) |  | [default to undefined]
**per_day_by_advertiser** | [**Array&lt;AmICitedAdsRadarAdvertiserDay&gt;**](AmICitedAdsRadarAdvertiserDay.md) |  | [default to undefined]
**ads** | [**Array&lt;AmICitedAdsRadarAd&gt;**](AmICitedAdsRadarAd.md) |  | [default to undefined]
**advertisers** | [**Array&lt;AmICitedAdsRadarAdvertiser&gt;**](AmICitedAdsRadarAdvertiser.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedAdsRadarResponse } from 'flowhunt';

const instance: AmICitedAdsRadarResponse = {
    workspace_id,
    domain_id,
    range,
    totals,
    previous,
    per_day,
    per_day_by_advertiser,
    ads,
    advertisers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
