# LlmsReviewComparisonRow

One host\'s llms.txt + homepage a11y scores in the competitor comparison.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**llms_txt_url** | **string** |  | [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**generated_at** | **string** |  | [optional] [default to undefined]
**a11y_score** | **number** |  | [optional] [default to undefined]
**a11y_generated_at** | **string** |  | [optional] [default to undefined]
**sitemap_urls_total** | **number** |  | [optional] [default to undefined]
**webmcp_detected** | **boolean** |  | [optional] [default to undefined]
**webmcp_kind** | **string** |  | [optional] [default to undefined]
**webmcp_tool_count** | **number** |  | [optional] [default to undefined]
**commerce_acp_detected** | **boolean** |  | [optional] [default to undefined]
**commerce_ucp_detected** | **boolean** |  | [optional] [default to undefined]
**cc_reachable** | **string** |  | [optional] [default to undefined]
**cc_index_status** | **string** |  | [optional] [default to undefined]
**cc_capture_count** | **number** |  | [optional] [default to undefined]
**cc_history** | [**Array&lt;CommonCrawlFootprintPointSchema&gt;**](CommonCrawlFootprintPointSchema.md) |  | [optional] [default to undefined]
**cc_latest** | [**CommonCrawlLatestSchema**](CommonCrawlLatestSchema.md) |  | [optional] [default to undefined]
**citation_count** | **number** |  | [optional] [default to undefined]
**is_you** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { LlmsReviewComparisonRow } from 'flowhunt';

const instance: LlmsReviewComparisonRow = {
    host,
    llms_txt_url,
    score,
    generated_at,
    a11y_score,
    a11y_generated_at,
    sitemap_urls_total,
    webmcp_detected,
    webmcp_kind,
    webmcp_tool_count,
    commerce_acp_detected,
    commerce_ucp_detected,
    cc_reachable,
    cc_index_status,
    cc_capture_count,
    cc_history,
    cc_latest,
    citation_count,
    is_you,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
