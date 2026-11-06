# SiteAuditIssuePageSchema

One page listed under an issue.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**issues** | **Array&lt;string&gt;** |  | [default to undefined]
**pagerank_rank** | **number** |  | [optional] [default to undefined]
**inbound_internal** | **number** |  | [default to undefined]
**click_depth** | **number** |  | [optional] [default to undefined]
**detail** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditIssuePageSchema } from 'flowhunt';

const instance: SiteAuditIssuePageSchema = {
    url,
    status_code,
    title,
    issues,
    pagerank_rank,
    inbound_internal,
    click_depth,
    detail,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
