# SiteAuditPageSchema

One page with its graph standing and its traffic side by side.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**is_indexable** | **boolean** |  | [optional] [default to undefined]
**pagerank** | **number** |  | [optional] [default to undefined]
**pagerank_weighted** | **number** |  | [optional] [default to undefined]
**pagerank_rank** | **number** |  | [optional] [default to undefined]
**inbound_internal** | **number** |  | [default to undefined]
**inbound_unique_sources** | **number** |  | [default to undefined]
**outbound_internal** | **number** |  | [default to undefined]
**outbound_external** | **number** |  | [default to undefined]
**click_depth** | **number** |  | [optional] [default to undefined]
**is_orphan** | **boolean** |  | [default to undefined]
**word_count** | **number** |  | [optional] [default to undefined]
**issue_count** | **number** |  | [default to undefined]
**error_count** | **number** |  | [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**paid_clicks** | **number** |  | [optional] [default to undefined]
**paid_impressions** | **number** |  | [optional] [default to undefined]
**in_sitemap** | **string** |  | [optional] [default to 'yes']
**organic_rank** | **number** |  | [optional] [default to undefined]
**link_equity_gap** | **number** |  | [optional] [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**response_ms** | **number** |  | [optional] [default to undefined]
**bytes** | **number** |  | [optional] [default to undefined]
**content_type** | **string** |  | [optional] [default to undefined]
**final_url** | **string** |  | [optional] [default to undefined]
**redirect_hops** | **number** |  | [default to undefined]
**page_type** | **string** |  | [optional] [default to undefined]
**content_format** | **string** |  | [optional] [default to undefined]
**content_angle** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditPageSchema } from 'flowhunt';

const instance: SiteAuditPageSchema = {
    url,
    status_code,
    title,
    is_indexable,
    pagerank,
    pagerank_weighted,
    pagerank_rank,
    inbound_internal,
    inbound_unique_sources,
    outbound_internal,
    outbound_external,
    click_depth,
    is_orphan,
    word_count,
    issue_count,
    error_count,
    organic_clicks,
    organic_impressions,
    paid_clicks,
    paid_impressions,
    in_sitemap,
    organic_rank,
    link_equity_gap,
    fetched_at,
    response_ms,
    bytes,
    content_type,
    final_url,
    redirect_hops,
    page_type,
    content_format,
    content_angle,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
