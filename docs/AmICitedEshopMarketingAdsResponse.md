# AmICitedEshopMarketingAdsResponse

The complete measured marketing and advertising report group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**delivery_trend** | [**Array&lt;AmICitedAdDeliveryPoint&gt;**](AmICitedAdDeliveryPoint.md) |  | [default to undefined]
**efficiency_trend** | [**Array&lt;AmICitedAdEfficiencyPoint&gt;**](AmICitedAdEfficiencyPoint.md) |  | [default to undefined]
**daily_cpo_roas** | [**Array&lt;AmICitedAdPeriodPerformance&gt;**](AmICitedAdPeriodPerformance.md) |  | [default to undefined]
**weekly_cpo_roas** | [**Array&lt;AmICitedAdPeriodPerformance&gt;**](AmICitedAdPeriodPerformance.md) |  | [default to undefined]
**campaign_performance** | [**Array&lt;AmICitedCampaignPerformance&gt;**](AmICitedCampaignPerformance.md) |  | [default to undefined]
**campaign_spend_mix** | [**Array&lt;AmICitedCampaignSpendShare&gt;**](AmICitedCampaignSpendShare.md) |  | [default to undefined]
**hourly_ads_vs_orders** | [**Array&lt;AmICitedHourlyAdsOrders&gt;**](AmICitedHourlyAdsOrders.md) |  | [default to undefined]
**weekday_effectiveness** | [**Array&lt;AmICitedWeekdayEffectiveness&gt;**](AmICitedWeekdayEffectiveness.md) |  | [default to undefined]
**spend_buckets** | [**Array&lt;AmICitedSpendBucketEffectiveness&gt;**](AmICitedSpendBucketEffectiveness.md) |  | [default to undefined]
**spend_reconciliation** | [**Array&lt;AmICitedSpendReconciliation&gt;**](AmICitedSpendReconciliation.md) |  | [default to undefined]
**connected_ad_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**missing_ad_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**has_ad_data** | **boolean** | Derived from connected ad platforms, not from whether rows exist. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**spend_by_source** | [**Array&lt;AmICitedMarketingSpendSourceDay&gt;**](AmICitedMarketingSpendSourceDay.md) | Daily spend from ad platforms, custom channels and unassigned costs. Imported channel rows replace linked costs on their dates. Absent delivery observations are null, never measured zeros. | [optional] [default to undefined]
**ad_impact_verdict** | [**AmICitedAdImpactVerdict**](AmICitedAdImpactVerdict.md) |  | [default to undefined]
**incrementality_comparison** | [**AmICitedIncrementalityComparison**](AmICitedIncrementalityComparison.md) |  | [default to undefined]
**attribution_qa** | [**AmICitedAttributionQa**](AmICitedAttributionQa.md) |  | [default to undefined]
**ads_correlations** | [**AmICitedAdsCorrelations**](AmICitedAdsCorrelations.md) |  | [default to undefined]
**downtime** | [**AmICitedDowntime**](AmICitedDowntime.md) | Site downtime in the window and the estimated ad spend that ran during it. | [optional] [default to undefined]
**window_totals** | [**AmICitedComparisonDictStrUnionIntFloatNoneType**](AmICitedComparisonDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]
**delivery_trend_comparisons** | [**Array&lt;AmICitedComparisonAmICitedAdDeliveryPoint&gt;**](AmICitedComparisonAmICitedAdDeliveryPoint.md) |  | [optional] [default to undefined]
**efficiency_trend_comparisons** | [**Array&lt;AmICitedComparisonAmICitedAdEfficiencyPoint&gt;**](AmICitedComparisonAmICitedAdEfficiencyPoint.md) |  | [optional] [default to undefined]
**daily_cpo_roas_comparisons** | [**Array&lt;AmICitedComparisonAmICitedAdPeriodPerformance&gt;**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional] [default to undefined]
**weekly_cpo_roas_comparisons** | [**Array&lt;AmICitedComparisonAmICitedAdPeriodPerformance&gt;**](AmICitedComparisonAmICitedAdPeriodPerformance.md) |  | [optional] [default to undefined]
**campaign_performance_comparisons** | [**Array&lt;AmICitedComparisonAmICitedCampaignPerformance&gt;**](AmICitedComparisonAmICitedCampaignPerformance.md) |  | [optional] [default to undefined]
**campaign_spend_mix_comparisons** | [**Array&lt;AmICitedComparisonAmICitedCampaignSpendShare&gt;**](AmICitedComparisonAmICitedCampaignSpendShare.md) |  | [optional] [default to undefined]
**hourly_ads_vs_orders_comparisons** | [**Array&lt;AmICitedComparisonAmICitedHourlyAdsOrders&gt;**](AmICitedComparisonAmICitedHourlyAdsOrders.md) |  | [optional] [default to undefined]
**weekday_effectiveness_comparisons** | [**Array&lt;AmICitedComparisonAmICitedWeekdayEffectiveness&gt;**](AmICitedComparisonAmICitedWeekdayEffectiveness.md) |  | [optional] [default to undefined]
**spend_bucket_comparisons** | [**Array&lt;AmICitedComparisonAmICitedSpendBucketEffectiveness&gt;**](AmICitedComparisonAmICitedSpendBucketEffectiveness.md) |  | [optional] [default to undefined]
**spend_reconciliation_comparisons** | [**Array&lt;AmICitedComparisonAmICitedSpendReconciliation&gt;**](AmICitedComparisonAmICitedSpendReconciliation.md) |  | [optional] [default to undefined]
**per_date_comparison_unavailable_reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopMarketingAdsResponse } from 'flowhunt';

const instance: AmICitedEshopMarketingAdsResponse = {
    delivery_trend,
    efficiency_trend,
    daily_cpo_roas,
    weekly_cpo_roas,
    campaign_performance,
    campaign_spend_mix,
    hourly_ads_vs_orders,
    weekday_effectiveness,
    spend_buckets,
    spend_reconciliation,
    connected_ad_platforms,
    missing_ad_platforms,
    has_ad_data,
    currency_code,
    spend_by_source,
    ad_impact_verdict,
    incrementality_comparison,
    attribution_qa,
    ads_correlations,
    downtime,
    window_totals,
    delivery_trend_comparisons,
    efficiency_trend_comparisons,
    daily_cpo_roas_comparisons,
    weekly_cpo_roas_comparisons,
    campaign_performance_comparisons,
    campaign_spend_mix_comparisons,
    hourly_ads_vs_orders_comparisons,
    weekday_effectiveness_comparisons,
    spend_bucket_comparisons,
    spend_reconciliation_comparisons,
    per_date_comparison_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
