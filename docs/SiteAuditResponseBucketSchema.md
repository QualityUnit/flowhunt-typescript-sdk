# SiteAuditResponseBucketSchema

How the site answered during one slice of the scan.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start** | **string** |  | [default to undefined]
**requests** | **number** |  | [default to undefined]
**failures** | **number** |  | [default to undefined]
**median_ms** | **number** |  | [optional] [default to undefined]
**p95_ms** | **number** |  | [optional] [default to undefined]
**max_ms** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditResponseBucketSchema } from 'flowhunt';

const instance: SiteAuditResponseBucketSchema = {
    start,
    requests,
    failures,
    median_ms,
    p95_ms,
    max_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
