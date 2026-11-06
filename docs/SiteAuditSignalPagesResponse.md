# SiteAuditSignalPagesResponse

Audited URLs carrying a numeric value for one signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**signal** | **string** |  | [default to undefined]
**pages** | [**Array&lt;SiteAuditSignalPageSchema&gt;**](SiteAuditSignalPageSchema.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**sampled** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SiteAuditSignalPagesResponse } from 'flowhunt';

const instance: SiteAuditSignalPagesResponse = {
    run_id,
    signal,
    pages,
    total,
    limit,
    offset,
    sampled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
