# SiteAuditInternalLinksResponse

How one domain\'s internal links are spread, and what they earn.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scan_date** | **string** |  | [default to undefined]
**traffic_since** | **string** |  | [default to undefined]
**traffic_until** | **string** |  | [default to undefined]
**pages** | **number** |  | [default to undefined]
**internal_links** | **number** |  | [default to undefined]
**internal_links_body** | **number** |  | [optional] [default to 0]
**linked_pages** | **number** |  | [default to undefined]
**avg_outbound_internal** | **number** |  | [default to undefined]
**avg_outbound_internal_body** | **number** |  | [optional] [default to 0.0]
**median_outbound_internal** | **number** |  | [optional] [default to undefined]
**orphan_pages** | **number** |  | [default to undefined]
**pages_without_outbound** | **number** |  | [default to undefined]
**median_click_depth** | **number** |  | [optional] [default to undefined]
**max_click_depth** | **number** |  | [optional] [default to undefined]
**broken_internal_links** | **number** |  | [default to undefined]
**equity_bands** | [**Array&lt;SiteAuditEquityBandSchema&gt;**](SiteAuditEquityBandSchema.md) |  | [default to undefined]
**equity_gini** | **number** |  | [optional] [default to undefined]
**equity_top_decile_share** | **number** |  | [optional] [default to undefined]
**depth_bands** | [**Array&lt;SiteAuditDepthBandSchema&gt;**](SiteAuditDepthBandSchema.md) |  | [default to undefined]
**correlations** | [**Array&lt;SiteAuditCorrelationSchema&gt;**](SiteAuditCorrelationSchema.md) |  | [default to undefined]
**opportunities** | [**Array&lt;SiteAuditLinkOpportunitySchema&gt;**](SiteAuditLinkOpportunitySchema.md) |  | [default to undefined]
**points** | [**Array&lt;SiteAuditLinkPointSchema&gt;**](SiteAuditLinkPointSchema.md) |  | [default to undefined]
**placements** | [**Array&lt;SiteAuditPlacementCountSchema&gt;**](SiteAuditPlacementCountSchema.md) |  | [default to undefined]
**drift_performance** | [**SiteAuditLinkDriftPerformanceSchema**](SiteAuditLinkDriftPerformanceSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditInternalLinksResponse } from 'flowhunt';

const instance: SiteAuditInternalLinksResponse = {
    run_id,
    scan_date,
    traffic_since,
    traffic_until,
    pages,
    internal_links,
    internal_links_body,
    linked_pages,
    avg_outbound_internal,
    avg_outbound_internal_body,
    median_outbound_internal,
    orphan_pages,
    pages_without_outbound,
    median_click_depth,
    max_click_depth,
    broken_internal_links,
    equity_bands,
    equity_gini,
    equity_top_decile_share,
    depth_bands,
    correlations,
    opportunities,
    points,
    placements,
    drift_performance,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
