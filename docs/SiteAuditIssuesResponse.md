# SiteAuditIssuesResponse

The pages that tripped one issue, paginated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**code** | **string** |  | [default to undefined]
**severity** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**pages** | [**Array&lt;SiteAuditIssuePageSchema&gt;**](SiteAuditIssuePageSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditIssuesResponse } from 'flowhunt';

const instance: SiteAuditIssuesResponse = {
    run_id,
    code,
    severity,
    category,
    total,
    limit,
    offset,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
