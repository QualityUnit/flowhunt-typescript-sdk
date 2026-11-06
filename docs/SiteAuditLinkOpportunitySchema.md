# SiteAuditLinkOpportunitySchema

A page the searchers found and the internal graph under-links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**inbound_internal** | **number** |  | [default to undefined]
**inbound_unique_sources** | **number** |  | [default to undefined]
**pagerank_rank** | **number** |  | [optional] [default to undefined]
**organic_rank** | **number** |  | [optional] [default to undefined]
**link_equity_gap** | **number** |  | [optional] [default to undefined]
**click_depth** | **number** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**queries_per_link** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditLinkOpportunitySchema } from 'flowhunt';

const instance: SiteAuditLinkOpportunitySchema = {
    url,
    inbound_internal,
    inbound_unique_sources,
    pagerank_rank,
    organic_rank,
    link_equity_gap,
    click_depth,
    organic_clicks,
    organic_impressions,
    queries_per_link,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
