# SiteAuditRunSchema

One quoted, scheduled, running or finished scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**stop_reason** | **string** |  | [optional] [default to undefined]
**url_total** | **number** |  | [default to undefined]
**urls_planned** | **number** |  | [default to undefined]
**urls_fetched** | **number** |  | [default to undefined]
**urls_failed** | **number** |  | [default to undefined]
**links_found** | **number** |  | [default to undefined]
**quoted_micro_credits** | **number** |  | [default to undefined]
**charged_micro_credits** | **number** |  | [default to undefined]
**quoted_credits** | **number** |  | [default to undefined]
**charged_credits** | **number** |  | [default to undefined]
**current_rps** | **number** |  | [optional] [default to undefined]
**params** | [**SiteAuditParamsSchema**](SiteAuditParamsSchema.md) |  | [default to undefined]
**scan_date** | **string** |  | [optional] [default to undefined]
**parent_run_id** | **string** |  | [optional] [default to undefined]
**scheduled_for** | **string** |  | [optional] [default to undefined]
**quote_expires_at** | **string** |  | [optional] [default to undefined]
**confirmed_at** | **string** |  | [optional] [default to undefined]
**started_at** | **string** |  | [optional] [default to undefined]
**finished_at** | **string** |  | [optional] [default to undefined]
**last_progress_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**last_error** | **string** |  | [optional] [default to undefined]
**progress** | **number** |  | [default to undefined]
**pages_per_minute** | **number** |  | [optional] [default to undefined]
**estimated_finish_at** | **string** |  | [optional] [default to undefined]
**slowed_down** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SiteAuditRunSchema } from 'flowhunt';

const instance: SiteAuditRunSchema = {
    run_id,
    domain_id,
    status,
    stop_reason,
    url_total,
    urls_planned,
    urls_fetched,
    urls_failed,
    links_found,
    quoted_micro_credits,
    charged_micro_credits,
    quoted_credits,
    charged_credits,
    current_rps,
    params,
    scan_date,
    parent_run_id,
    scheduled_for,
    quote_expires_at,
    confirmed_at,
    started_at,
    finished_at,
    last_progress_at,
    created_at,
    last_error,
    progress,
    pages_per_minute,
    estimated_finish_at,
    slowed_down,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
