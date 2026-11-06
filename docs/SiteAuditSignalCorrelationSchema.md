# SiteAuditSignalCorrelationSchema

Within-query association between one page signal and organic position.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**signal** | **string** |  | [default to undefined]
**correlation** | **number** |  | [default to undefined]
**urls** | **number** |  | [default to undefined]
**query_url_pairs** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**position_delta** | **number** |  | [default to undefined]
**comparison_queries** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditSignalCorrelationSchema } from 'flowhunt';

const instance: SiteAuditSignalCorrelationSchema = {
    signal,
    correlation,
    urls,
    query_url_pairs,
    impressions,
    clicks,
    position_delta,
    comparison_queries,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
