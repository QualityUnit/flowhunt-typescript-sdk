# MmmPriorMetadata

Explicit prior choices needed to reproduce and interpret one fit.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**media_effects_distribution** | **string** |  | [default to undefined]
**paid_media_prior_type** | **string** |  | [default to undefined]
**organic_media_prior_type** | **string** |  | [optional] [default to undefined]
**coefficient_prior_location** | **number** |  | [optional] [default to undefined]
**coefficient_prior_scale** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { MmmPriorMetadata } from 'flowhunt';

const instance: MmmPriorMetadata = {
    media_effects_distribution,
    paid_media_prior_type,
    organic_media_prior_type,
    coefficient_prior_location,
    coefficient_prior_scale,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
