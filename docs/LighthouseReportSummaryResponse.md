# LighthouseReportSummaryResponse

Compact durable history entry for one Lighthouse execution.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**report_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**strategy** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**urls_planned** | **number** |  | [default to undefined]
**urls_completed** | **number** |  | [default to undefined]
**urls_failed** | **number** |  | [default to undefined]
**urls** | **Array&lt;string&gt;** |  | [default to undefined]
**measurement** | [**LighthousePageMeasurement**](LighthousePageMeasurement.md) |  | [optional] [default to undefined]
**archived_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LighthouseReportSummaryResponse } from 'flowhunt';

const instance: LighthouseReportSummaryResponse = {
    report_id,
    domain_id,
    strategy,
    status,
    source,
    run_id,
    created_at,
    updated_at,
    urls_planned,
    urls_completed,
    urls_failed,
    urls,
    measurement,
    archived_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
