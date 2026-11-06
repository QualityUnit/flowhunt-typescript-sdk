# AmICitedUnifiedKeywordsResponse

One page of the unified cross-channel keyword table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedReportDateRangeResponse**](AmICitedReportDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedReportDateRangeResponse**](AmICitedReportDateRangeResponse.md) |  | [optional] [default to undefined]
**platforms** | [**Array&lt;AmICitedUnifiedKeywordPlatformResponse&gt;**](AmICitedUnifiedKeywordPlatformResponse.md) |  | [optional] [default to undefined]
**source_freshness** | [**Array&lt;AmICitedUnifiedKeywordSourceFreshnessResponse&gt;**](AmICitedUnifiedKeywordSourceFreshnessResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedUnifiedKeywordResponse&gt;**](AmICitedUnifiedKeywordResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**currencies** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**mixed_currencies** | **boolean** |  | [optional] [default to false]
**brand_split** | [**AmICitedUnifiedKeywordBrandSplitResponse**](AmICitedUnifiedKeywordBrandSplitResponse.md) |  | [optional] [default to undefined]
**intent_split** | [**Array&lt;AmICitedUnifiedKeywordIntentBucket&gt;**](AmICitedUnifiedKeywordIntentBucket.md) |  | [optional] [default to undefined]
**organic_totals** | [**AmICitedUnifiedKeywordOrganicTotalsResponse**](AmICitedUnifiedKeywordOrganicTotalsResponse.md) |  | [optional] [default to undefined]
**brand_terms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**brand_terms_configured** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedUnifiedKeywordsResponse } from 'flowhunt';

const instance: AmICitedUnifiedKeywordsResponse = {
    date_range,
    comparison_date_range,
    platforms,
    source_freshness,
    items,
    total,
    currencies,
    mixed_currencies,
    brand_split,
    intent_split,
    organic_totals,
    brand_terms,
    brand_terms_configured,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
