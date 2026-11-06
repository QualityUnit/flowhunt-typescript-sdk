# ProviderVisibilitySchema

One AI model\'s row: progress while running, score once done.  ``status`` is what the UI renders as the per-model loading indicator: ``pending`` → ``querying`` → ``analyzing`` → ``success`` / ``failure``. Every scored field is null until that row reaches ``success``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**visibility_score** | **number** |  | [optional] [default to undefined]
**share_of_voice** | **number** |  | [optional] [default to undefined]
**mentioned** | **boolean** |  | [optional] [default to undefined]
**sentiment** | **string** |  | [optional] [default to undefined]
**analysis** | **string** |  | [optional] [default to undefined]
**brand_website** | **string** |  | [optional] [default to undefined]
**competitors** | [**Array&lt;BrandCompetitorSchema&gt;**](BrandCompetitorSchema.md) |  | [optional] [default to undefined]
**raw_response** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ProviderVisibilitySchema } from 'flowhunt';

const instance: ProviderVisibilitySchema = {
    provider,
    status,
    visibility_score,
    share_of_voice,
    mentioned,
    sentiment,
    analysis,
    brand_website,
    competitors,
    raw_response,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
