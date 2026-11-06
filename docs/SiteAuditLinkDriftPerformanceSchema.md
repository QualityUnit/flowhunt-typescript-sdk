# SiteAuditLinkDriftPerformanceSchema

How anchor-text drift lines up with what the destination page earns.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**measured_links** | **number** |  | [default to undefined]
**unmeasured_links** | **number** |  | [default to undefined]
**bands** | [**Array&lt;SiteAuditLinkDriftBandSchema&gt;**](SiteAuditLinkDriftBandSchema.md) |  | [default to undefined]
**correlations** | [**Array&lt;SiteAuditCorrelationSchema&gt;**](SiteAuditCorrelationSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditLinkDriftPerformanceSchema } from 'flowhunt';

const instance: SiteAuditLinkDriftPerformanceSchema = {
    measured_links,
    unmeasured_links,
    bands,
    correlations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
