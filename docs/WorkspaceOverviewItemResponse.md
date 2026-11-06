# WorkspaceOverviewItemResponse

Serialize every overview component for one owned domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [default to undefined]
**domain** | **string** |  | [default to undefined]
**brand** | **string** |  | [optional] [default to undefined]
**homepage_url** | **string** |  | [default to undefined]
**setup_status** | **string** |  | [default to undefined]
**credit_blocked_at** | **string** |  | [optional] [default to undefined]
**organic** | [**OrganicOverviewResponse**](OrganicOverviewResponse.md) |  | [default to undefined]
**audit** | [**AuditOverviewResponse**](AuditOverviewResponse.md) |  | [default to undefined]
**uptime** | [**UptimeOverviewResponse**](UptimeOverviewResponse.md) |  | [default to undefined]
**sources** | [**Array&lt;SourceOverviewResponse&gt;**](SourceOverviewResponse.md) |  | [optional] [default to undefined]
**flags** | [**Array&lt;OverviewFlagResponse&gt;**](OverviewFlagResponse.md) |  | [optional] [default to undefined]
**ai_share_of_voice** | [**AiShareOfVoiceOverviewResponse**](AiShareOfVoiceOverviewResponse.md) |  | [default to undefined]
**audit_error_pages** | [**AuditErrorPagesOverviewResponse**](AuditErrorPagesOverviewResponse.md) |  | [default to undefined]
**referring_domains** | [**ReferringDomainsOverviewResponse**](ReferringDomainsOverviewResponse.md) |  | [default to undefined]
**core_web_vitals** | [**CoreWebVitalsOverviewResponse**](CoreWebVitalsOverviewResponse.md) |  | [default to undefined]
**eshop_revenue** | [**EshopRevenueOverviewResponse**](EshopRevenueOverviewResponse.md) |  | [default to undefined]
**losing_pages** | [**LosingPagesOverviewResponse**](LosingPagesOverviewResponse.md) |  | [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { WorkspaceOverviewItemResponse } from 'flowhunt';

const instance: WorkspaceOverviewItemResponse = {
    domain_id,
    domain,
    brand,
    homepage_url,
    setup_status,
    credit_blocked_at,
    organic,
    audit,
    uptime,
    sources,
    flags,
    ai_share_of_voice,
    audit_error_pages,
    referring_domains,
    core_web_vitals,
    eshop_revenue,
    losing_pages,
    tags,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
