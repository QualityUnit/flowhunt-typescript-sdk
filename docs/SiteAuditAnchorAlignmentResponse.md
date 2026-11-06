# SiteAuditAnchorAlignmentResponse

How a page is described by its links, by searchers and by its ads.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**since** | **string** |  | [default to undefined]
**until** | **string** |  | [default to undefined]
**anchors** | [**Array&lt;SiteAuditTermSchema&gt;**](SiteAuditTermSchema.md) |  | [default to undefined]
**organic_queries** | [**Array&lt;SiteAuditTermSchema&gt;**](SiteAuditTermSchema.md) |  | [default to undefined]
**paid_search_terms** | [**Array&lt;SiteAuditTermSchema&gt;**](SiteAuditTermSchema.md) |  | [default to undefined]
**anchor_query_overlap** | **number** |  | [optional] [default to undefined]
**anchor_paid_overlap** | **number** |  | [optional] [default to undefined]
**missing_from_anchors** | **Array&lt;string&gt;** |  | [default to undefined]

## Example

```typescript
import { SiteAuditAnchorAlignmentResponse } from 'flowhunt';

const instance: SiteAuditAnchorAlignmentResponse = {
    url,
    since,
    until,
    anchors,
    organic_queries,
    paid_search_terms,
    anchor_query_overlap,
    anchor_paid_overlap,
    missing_from_anchors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
