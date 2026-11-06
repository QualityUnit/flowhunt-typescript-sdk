# SiteAuditResponseTimesResponse

The response-time timeline of one run, for the chart and its summary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**bucket_seconds** | **number** |  | [default to undefined]
**buckets** | [**Array&lt;SiteAuditResponseBucketSchema&gt;**](SiteAuditResponseBucketSchema.md) |  | [default to undefined]
**median_ms** | **number** |  | [optional] [default to undefined]
**p95_ms** | **number** |  | [optional] [default to undefined]
**max_ms** | **number** |  | [optional] [default to undefined]
**timeout_ms** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditResponseTimesResponse } from 'flowhunt';

const instance: SiteAuditResponseTimesResponse = {
    run_id,
    bucket_seconds,
    buckets,
    median_ms,
    p95_ms,
    max_ms,
    timeout_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
