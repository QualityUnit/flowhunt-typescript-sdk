# SiteAuditOverviewResponse

The headline numbers of one run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | [default to undefined]
**pages_total** | **number** |  | [default to undefined]
**pages_html** | **number** |  | [default to undefined]
**pages_indexable** | **number** |  | [default to undefined]
**status_buckets** | **{ [key: string]: number; }** |  | [default to undefined]
**pages_with_errors** | **number** |  | [default to undefined]
**pages_with_warnings** | **number** |  | [default to undefined]
**issue_counts** | [**Array&lt;SiteAuditIssueCountSchema&gt;**](SiteAuditIssueCountSchema.md) |  | [default to undefined]
**internal_edges** | **number** |  | [default to undefined]
**external_edges** | **number** |  | [default to undefined]
**external_domains** | **number** |  | [default to undefined]
**avg_outbound_internal** | **number** |  | [default to undefined]
**orphan_pages** | **number** |  | [default to undefined]
**max_click_depth** | **number** |  | [optional] [default to undefined]
**depth_histogram** | **{ [key: string]: number; }** |  | [default to undefined]
**hreflang_pages** | **number** |  | [default to undefined]
**hreflang_missing_return_pages** | **number** |  | [default to undefined]
**avg_response_ms** | **number** |  | [optional] [default to undefined]
**median_word_count** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditOverviewResponse } from 'flowhunt';

const instance: SiteAuditOverviewResponse = {
    run,
    pages_total,
    pages_html,
    pages_indexable,
    status_buckets,
    pages_with_errors,
    pages_with_warnings,
    issue_counts,
    internal_edges,
    external_edges,
    external_domains,
    avg_outbound_internal,
    orphan_pages,
    max_click_depth,
    depth_histogram,
    hreflang_pages,
    hreflang_missing_return_pages,
    avg_response_ms,
    median_word_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
