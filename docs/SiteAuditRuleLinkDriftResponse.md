# SiteAuditRuleLinkDriftResponse

The aggregates behind the rule-link drift charts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**rule_id** | **string** |  | [optional] [default to undefined]
**authored_only** | **boolean** |  | [default to undefined]
**average_drift_from_destination** | **number** |  | [optional] [default to undefined]
**links_with_destination_drift** | **number** |  | [default to undefined]
**average_drift_from_keyword** | **number** |  | [optional] [default to undefined]
**links_with_keyword_drift** | **number** |  | [default to undefined]
**unmeasured_links** | **number** |  | [default to undefined]
**bands** | [**Array&lt;SiteAuditRuleLinkDriftBandSchema&gt;**](SiteAuditRuleLinkDriftBandSchema.md) |  | [default to undefined]
**traffic_buckets** | **Array&lt;string&gt;** |  | [default to undefined]
**traffic_by_drift** | [**Array&lt;SiteAuditRuleLinkTrafficCellSchema&gt;**](SiteAuditRuleLinkTrafficCellSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditRuleLinkDriftResponse } from 'flowhunt';

const instance: SiteAuditRuleLinkDriftResponse = {
    run_id,
    rule_id,
    authored_only,
    average_drift_from_destination,
    links_with_destination_drift,
    average_drift_from_keyword,
    links_with_keyword_drift,
    unmeasured_links,
    bands,
    traffic_buckets,
    traffic_by_drift,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
