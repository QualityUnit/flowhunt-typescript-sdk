# AmICitedIndexBloatResponse

One page of index-bloat rows, with the totals they were cut from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedIndexBloatDateRangeResponse**](AmICitedIndexBloatDateRangeResponse.md) |  | [default to undefined]
**directory** | **string** |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**thresholds** | [**AmICitedIndexBloatThresholdsResponse**](AmICitedIndexBloatThresholdsResponse.md) |  | [default to undefined]
**funnel** | [**AmICitedIndexBloatFunnelResponse**](AmICitedIndexBloatFunnelResponse.md) |  | [default to undefined]
**directories** | [**Array&lt;AmICitedIndexBloatDirectoryResponse&gt;**](AmICitedIndexBloatDirectoryResponse.md) |  | [optional] [default to undefined]
**directories_total** | **number** |  | [optional] [default to 0]
**age_bands** | [**Array&lt;AmICitedIndexBloatAgeBandResponse&gt;**](AmICitedIndexBloatAgeBandResponse.md) |  | [optional] [default to undefined]
**sitemap_observed_since** | **string** |  | [optional] [default to undefined]
**verdict_coverage** | [**AmICitedIndexBloatCoverageResponse**](AmICitedIndexBloatCoverageResponse.md) |  | [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedIndexBloatRowResponse&gt;**](AmICitedIndexBloatRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedIndexBloatResponse } from 'flowhunt';

const instance: AmICitedIndexBloatResponse = {
    date_range,
    directory,
    platforms,
    thresholds,
    funnel,
    directories,
    directories_total,
    age_bands,
    sitemap_observed_since,
    verdict_coverage,
    warnings,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
