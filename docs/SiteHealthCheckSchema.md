# SiteHealthCheckSchema

One scored check\'s outcome, as the report renders it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**pillar** | **string** |  | [default to undefined]
**weight** | **number** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**observed** | **string** |  | [optional] [default to undefined]
**threshold** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteHealthCheckSchema } from 'flowhunt';

const instance: SiteHealthCheckSchema = {
    id,
    pillar,
    weight,
    label,
    status,
    observed,
    threshold,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
