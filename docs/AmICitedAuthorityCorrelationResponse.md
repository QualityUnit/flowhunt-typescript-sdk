# AmICitedAuthorityCorrelationResponse

Authority against rank: two heatmaps, a scatter, and what they rest on.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityCorrelationDateRangeResponse**](AmICitedAuthorityCorrelationDateRangeResponse.md) |  | [default to undefined]
**coverage** | [**AmICitedAuthorityCoverageResponse**](AmICitedAuthorityCoverageResponse.md) |  | [default to undefined]
**bands** | [**AmICitedAuthorityBandsResponse**](AmICitedAuthorityBandsResponse.md) |  | [default to undefined]
**authority_heatmap** | [**Array&lt;AmICitedAuthorityCorrelationCellResponse&gt;**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] [default to undefined]
**backlinks_heatmap** | [**Array&lt;AmICitedAuthorityCorrelationCellResponse&gt;**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] [default to undefined]
**referring_domains_heatmap** | [**Array&lt;AmICitedAuthorityCorrelationCellResponse&gt;**](AmICitedAuthorityCorrelationCellResponse.md) |  | [optional] [default to undefined]
**points** | [**Array&lt;AmICitedAuthorityHostResponse&gt;**](AmICitedAuthorityHostResponse.md) |  | [optional] [default to undefined]
**authority_correlation** | **number** |  | [optional] [default to undefined]
**backlinks_correlation** | **number** |  | [optional] [default to undefined]
**referring_domains_correlation** | **number** |  | [optional] [default to undefined]
**correlation_matrix** | [**Array&lt;AmICitedAuthorityCorrelationPairResponse&gt;**](AmICitedAuthorityCorrelationPairResponse.md) |  | [optional] [default to undefined]
**matrix_metrics** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**min_pairs_for_correlation** | **number** |  | [default to undefined]
**items** | [**Array&lt;AmICitedAuthorityHostResponse&gt;**](AmICitedAuthorityHostResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAuthorityCorrelationResponse } from 'flowhunt';

const instance: AmICitedAuthorityCorrelationResponse = {
    date_range,
    coverage,
    bands,
    authority_heatmap,
    backlinks_heatmap,
    referring_domains_heatmap,
    points,
    authority_correlation,
    backlinks_correlation,
    referring_domains_correlation,
    correlation_matrix,
    matrix_metrics,
    min_pairs_for_correlation,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
