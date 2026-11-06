# SiteAuditSignalPageSchema

One audited URL\'s value for the selected signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**signal_value** | **number** |  | [default to undefined]
**organic_queries** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**impressions** | **number** |  | [optional] [default to undefined]
**clicks** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditSignalPageSchema } from 'flowhunt';

const instance: SiteAuditSignalPageSchema = {
    url,
    signal_value,
    organic_queries,
    avg_position,
    impressions,
    clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
