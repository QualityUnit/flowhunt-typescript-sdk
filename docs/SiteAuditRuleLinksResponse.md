# SiteAuditRuleLinksResponse

One page of internal edges, rule-authored or not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**rule_id** | **string** |  | [optional] [default to undefined]
**authored_only** | **boolean** |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**sampled** | **boolean** |  | [optional] [default to false]
**links** | [**Array&lt;SiteAuditRuleLinkSchema&gt;**](SiteAuditRuleLinkSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditRuleLinksResponse } from 'flowhunt';

const instance: SiteAuditRuleLinksResponse = {
    run_id,
    rule_id,
    authored_only,
    total,
    limit,
    offset,
    sampled,
    links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
