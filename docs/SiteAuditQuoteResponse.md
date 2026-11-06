# SiteAuditQuoteResponse

A priced offer to scan the domain; confirm it by ``run_id`` before it expires.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run** | [**SiteAuditRunSchema**](SiteAuditRunSchema.md) |  | [default to undefined]
**micro_credits_per_url** | **number** |  | [default to undefined]
**available_micro_credits** | **number** |  | [default to undefined]
**plan_max_urls** | **number** |  | [default to undefined]
**counted_now** | **boolean** |  | [default to undefined]

## Example

```typescript
import { SiteAuditQuoteResponse } from 'flowhunt';

const instance: SiteAuditQuoteResponse = {
    run,
    micro_credits_per_url,
    available_micro_credits,
    plan_max_urls,
    counted_now,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
