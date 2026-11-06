# SiteAuditLinksResponse

Edges into or out of one page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**direction** | **string** |  | [default to undefined]
**include_removed** | **boolean** |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**links** | [**Array&lt;SiteAuditLinkSchema&gt;**](SiteAuditLinkSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditLinksResponse } from 'flowhunt';

const instance: SiteAuditLinksResponse = {
    url,
    direction,
    include_removed,
    total,
    limit,
    offset,
    links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
