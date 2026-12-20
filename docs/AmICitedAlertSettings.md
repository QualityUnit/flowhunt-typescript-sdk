# AmICitedAlertSettings

Per-domain performance and data-health alert thresholds.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **boolean** |  | [optional] [default to true]
**clicks_drop_percent** | **number** |  | [optional] [default to 20]
**min_previous_clicks** | **number** |  | [optional] [default to 200]
**clicks_drop_scopes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**revenue_drop_percent** | **number** |  | [optional] [default to 20]
**revenue_comparison** | **string** |  | [optional] [default to RevenueComparisonEnum_PreviousPeriod]
**revenue_same_weekday_weeks** | **number** |  | [optional] [default to 4]
**keyword_top10_enabled** | **boolean** |  | [optional] [default to true]
**keyword_min_impressions** | **number** |  | [optional] [default to 100]
**keyword_tracked_only** | **boolean** |  | [optional] [default to false]
**ai_clicks_drop_enabled** | **boolean** |  | [optional] [default to true]
**min_previous_ai_clicks** | **number** |  | [optional] [default to 50]
**hourly_drop_enabled** | **boolean** |  | [optional] [default to true]
**data_health_enabled** | **boolean** |  | [optional] [default to true]
**channels** | [**AmICitedAlertChannels**](AmICitedAlertChannels.md) |  | [optional] [default to undefined]
**slack_integration_id** | **string** |  | [optional] [default to undefined]
**slack_channel_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAlertSettings } from 'flowhunt';

const instance: AmICitedAlertSettings = {
    enabled,
    clicks_drop_percent,
    min_previous_clicks,
    clicks_drop_scopes,
    revenue_drop_percent,
    revenue_comparison,
    revenue_same_weekday_weeks,
    keyword_top10_enabled,
    keyword_min_impressions,
    keyword_tracked_only,
    ai_clicks_drop_enabled,
    min_previous_ai_clicks,
    hourly_drop_enabled,
    data_health_enabled,
    channels,
    slack_integration_id,
    slack_channel_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
