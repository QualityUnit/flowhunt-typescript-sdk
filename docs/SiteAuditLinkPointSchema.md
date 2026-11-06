# SiteAuditLinkPointSchema

One page as a point on the links-against-performance chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**inbound_internal** | **number** |  | [default to undefined]
**outbound_internal** | **number** |  | [default to undefined]
**inbound_internal_body** | **number** |  | [optional] [default to 0]
**outbound_internal_body** | **number** |  | [optional] [default to 0]
**inbound_internal_paragraph** | **number** |  | [optional] [default to 0]
**click_depth** | **number** |  | [optional] [default to undefined]
**pagerank** | **number** |  | [optional] [default to undefined]
**organic_clicks** | **number** |  | [optional] [default to undefined]
**organic_impressions** | **number** |  | [optional] [default to undefined]
**organic_position** | **number** |  | [optional] [default to undefined]
**organic_queries** | **number** |  | [optional] [default to undefined]
**word_count** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditLinkPointSchema } from 'flowhunt';

const instance: SiteAuditLinkPointSchema = {
    url,
    inbound_internal,
    outbound_internal,
    inbound_internal_body,
    outbound_internal_body,
    inbound_internal_paragraph,
    click_depth,
    pagerank,
    organic_clicks,
    organic_impressions,
    organic_position,
    organic_queries,
    word_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
