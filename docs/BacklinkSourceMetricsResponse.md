# BacklinkSourceMetricsResponse

Full source-page metrics and up to 500 ranked keywords.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fetched_at** | **string** |  | [optional] [default to undefined]
**organic_keyword_count** | **number** |  | [optional] [default to undefined]
**organic_etv** | **number** |  | [optional] [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**domain_rank** | **number** |  | [optional] [default to undefined]
**spam_score** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**top_keywords** | [**Array&lt;BacklinkSourceKeywordSchema&gt;**](BacklinkSourceKeywordSchema.md) |  | [optional] [default to undefined]
**keywords** | [**Array&lt;BacklinkSourceKeywordSchema&gt;**](BacklinkSourceKeywordSchema.md) |  | [optional] [default to undefined]
**state** | [**SourceMetricsState**](SourceMetricsState.md) |  | [default to undefined]

## Example

```typescript
import { BacklinkSourceMetricsResponse } from 'flowhunt';

const instance: BacklinkSourceMetricsResponse = {
    fetched_at,
    organic_keyword_count,
    organic_etv,
    rank,
    domain_rank,
    spam_score,
    referring_domains,
    backlinks,
    top_keywords,
    keywords,
    state,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
