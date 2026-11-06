# RelationTimelineEntrySchema

One canonical/alternate edge and when the audit saw it change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**source_url_key** | **string** |  | [default to undefined]
**target_url** | **string** |  | [default to undefined]
**target_url_key** | **string** |  | [default to undefined]
**relation** | **string** |  | [default to undefined]
**hreflang** | **string** |  | [optional] [default to undefined]
**source** | **string** |  | [default to undefined]
**first_seen** | **string** |  | [default to undefined]
**last_seen** | **string** |  | [default to undefined]
**removed_at** | **string** |  | [optional] [default to undefined]
**existed_at_first_audit** | **boolean** |  | [default to undefined]
**changed_on** | **string** |  | [optional] [default to undefined]
**traffic_before** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional] [default to undefined]
**traffic_after** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [optional] [default to undefined]
**days_compared** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { RelationTimelineEntrySchema } from 'flowhunt';

const instance: RelationTimelineEntrySchema = {
    source_url,
    source_url_key,
    target_url,
    target_url_key,
    relation,
    hreflang,
    source,
    first_seen,
    last_seen,
    removed_at,
    existed_at_first_audit,
    changed_on,
    traffic_before,
    traffic_after,
    days_compared,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
