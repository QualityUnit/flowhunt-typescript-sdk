# SiteAuditAnchorTextsResponse

What a domain\'s internal links say, and what they get wrong.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scan_date** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**distinct_anchors** | **number** |  | [default to undefined]
**diversity** | **number** |  | [optional] [default to undefined]
**empty_anchors** | **number** |  | [default to undefined]
**generic_anchors** | **number** |  | [default to undefined]
**naked_url_anchors** | **number** |  | [default to undefined]
**terms** | [**Array&lt;SiteAuditAnchorTermSchema&gt;**](SiteAuditAnchorTermSchema.md) |  | [default to undefined]
**themes** | [**Array&lt;SiteAuditAnchorThemeSchema&gt;**](SiteAuditAnchorThemeSchema.md) |  | [default to undefined]
**targets** | [**Array&lt;SiteAuditAnchorTargetSchema&gt;**](SiteAuditAnchorTargetSchema.md) |  | [default to undefined]
**attributes** | [**Array&lt;SiteAuditLinkAttributeSchema&gt;**](SiteAuditLinkAttributeSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditAnchorTextsResponse } from 'flowhunt';

const instance: SiteAuditAnchorTextsResponse = {
    run_id,
    scan_date,
    links,
    distinct_anchors,
    diversity,
    empty_anchors,
    generic_anchors,
    naked_url_anchors,
    terms,
    themes,
    targets,
    attributes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
