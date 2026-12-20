# KeywordRevenueInsight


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

## Example

```typescript
import { KeywordRevenueInsight } from 'flowhunt';

const instance: KeywordRevenueInsight = {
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
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
