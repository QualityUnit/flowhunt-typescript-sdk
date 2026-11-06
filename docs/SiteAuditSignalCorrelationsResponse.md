# SiteAuditSignalCorrelationsResponse

Signal associations for a run and the samples used to calculate them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scan_date** | **string** |  | [default to undefined]
**traffic_since** | **string** |  | [default to undefined]
**traffic_until** | **string** |  | [default to undefined]
**urls_with_measurements** | **number** |  | [default to undefined]
**query_url_pairs** | **number** |  | [default to undefined]
**correlations** | [**Array&lt;SiteAuditSignalCorrelationSchema&gt;**](SiteAuditSignalCorrelationSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditSignalCorrelationsResponse } from 'flowhunt';

const instance: SiteAuditSignalCorrelationsResponse = {
    run_id,
    scan_date,
    traffic_since,
    traffic_until,
    urls_with_measurements,
    query_url_pairs,
    correlations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
