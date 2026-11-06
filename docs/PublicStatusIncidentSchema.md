# PublicStatusIncidentSchema

One public incident timeline entry without internals.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started_at** | **string** |  | [default to undefined]
**resolved_at** | **string** |  | [optional] [default to undefined]
**duration_seconds** | **number** |  | [default to undefined]
**affected_monitor_label** | **string** |  | [default to undefined]

## Example

```typescript
import { PublicStatusIncidentSchema } from 'flowhunt';

const instance: PublicStatusIncidentSchema = {
    started_at,
    resolved_at,
    duration_seconds,
    affected_monitor_label,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
