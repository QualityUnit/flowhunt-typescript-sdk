# SiteAuditPagesResponse

The run\'s pages, sorted and paginated, with traffic over the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**sort** | **string** |  | [default to undefined]
**descending** | **boolean** |  | [default to undefined]
**page_type** | **string** |  | [optional] [default to undefined]
**content_format** | **string** |  | [optional] [default to undefined]
**content_angle** | **string** |  | [optional] [default to undefined]
**traffic_since** | **string** |  | [default to undefined]
**traffic_until** | **string** |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**pages** | [**Array&lt;SiteAuditPageSchema&gt;**](SiteAuditPageSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditPagesResponse } from 'flowhunt';

const instance: SiteAuditPagesResponse = {
    run_id,
    sort,
    descending,
    page_type,
    content_format,
    content_angle,
    traffic_since,
    traffic_until,
    total,
    limit,
    offset,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
