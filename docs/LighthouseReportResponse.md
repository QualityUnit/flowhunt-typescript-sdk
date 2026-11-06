# LighthouseReportResponse

A scoped Lighthouse report job and its partial or archived results.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]
**strategy** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**expires_at** | **string** |  | [default to undefined]
**urls_available** | **number** |  | [default to undefined]
**directories_available** | **number** |  | [default to undefined]
**directories_sampled** | **number** |  | [default to undefined]
**urls_planned** | **number** |  | [default to undefined]
**urls_completed** | **number** |  | [default to undefined]
**urls_failed** | **number** |  | [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**archived_at** | **string** |  | [optional] [default to undefined]
**archive_error** | **string** |  | [optional] [default to undefined]
**pages** | [**Array&lt;LighthousePageReport&gt;**](LighthousePageReport.md) |  | [default to undefined]

## Example

```typescript
import { LighthouseReportResponse } from 'flowhunt';

const instance: LighthouseReportResponse = {
    report_id,
    domain_id,
    source,
    run_id,
    strategy,
    status,
    created_at,
    updated_at,
    expires_at,
    urls_available,
    directories_available,
    directories_sampled,
    urls_planned,
    urls_completed,
    urls_failed,
    error,
    archived_at,
    archive_error,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
