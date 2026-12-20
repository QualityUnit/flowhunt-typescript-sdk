# ResponseGetGscHourlyInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**report** | **string** |  | [default to undefined]
**model** | **string** |  | [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**keywords** | [**Array&lt;KeywordRevenueItem&gt;**](KeywordRevenueItem.md) |  | [default to undefined]
**keyword_count** | **number** |  | [default to undefined]
**attributed** | [**RevenueShare**](RevenueShare.md) |  | [default to undefined]
**hidden** | [**RevenueShare**](RevenueShare.md) |  | [default to undefined]
**unmatched** | [**RevenueShare**](RevenueShare.md) |  | [default to undefined]
**lag_buckets** | [**Array&lt;LagBucketItem&gt;**](LagBucketItem.md) |  | [default to undefined]
**organic_clicks** | **number** |  | [default to undefined]
**revenue_per_click** | **number** |  | [optional] [default to undefined]
**points** | [**Array&lt;PaidPoint&gt;**](PaidPoint.md) |  | [default to undefined]
**incidents** | [**Array&lt;AnomalyIncident&gt;**](AnomalyIncident.md) |  | [default to undefined]
**has_orders** | **boolean** |  | [default to undefined]
**events** | [**Array&lt;EventImpact&gt;**](EventImpact.md) |  | [default to undefined]
**window_hours** | **number** |  | [default to undefined]
**timezone** | **string** |  | [default to undefined]
**cells** | [**Array&lt;DemandCellItem&gt;**](DemandCellItem.md) |  | [default to undefined]
**countries** | [**Array&lt;CountryHourItem&gt;**](CountryHourItem.md) |  | [default to undefined]
**pulses** | [**Array&lt;BrandPulse&gt;**](BrandPulse.md) |  | [default to undefined]
**hours** | [**Array&lt;PaidHourItem&gt;**](PaidHourItem.md) |  | [default to undefined]
**intents** | [**Array&lt;IntentTotal&gt;**](IntentTotal.md) |  | [default to undefined]
**rows** | [**Array&lt;NewPageItem&gt;**](NewPageItem.md) |  | [default to undefined]
**history_start** | **string** |  | [optional] [default to undefined]
**restricted** | **boolean** |  | [default to undefined]

## Example

```typescript
import { ResponseGetGscHourlyInsight } from 'flowhunt';

const instance: ResponseGetGscHourlyInsight = {
    start_date,
    end_date,
    report,
    model,
    currency,
    keywords,
    keyword_count,
    attributed,
    hidden,
    unmatched,
    lag_buckets,
    organic_clicks,
    revenue_per_click,
    points,
    incidents,
    has_orders,
    events,
    window_hours,
    timezone,
    cells,
    countries,
    pulses,
    hours,
    intents,
    rows,
    history_start,
    restricted,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
