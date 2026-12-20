# SiteAuditLiveResponse

Run metadata plus a bounded page of live extraction facts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | [default to undefined]
**active** | **boolean** |  | [default to undefined]
**pages** | [**Array&lt;SiteAuditLivePageSchema&gt;**](SiteAuditLivePageSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditLiveResponse } from 'flowhunt';

const instance: SiteAuditLiveResponse = {
    run,
    active,
    pages,
    total,
    limit,
    offset,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
