# ImportantEventCountriesResponse

The supported-country catalog, sorted by name, with its freshness state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**countries** | [**Array&lt;ImportantEventCountrySchema&gt;**](ImportantEventCountrySchema.md) |  | [default to undefined]
**status** | [**ImportantEventsCoverageStatus**](ImportantEventsCoverageStatus.md) |  | [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**stale_age_seconds** | **number** |  | [default to undefined]

## Example

```typescript
import { ImportantEventCountriesResponse } from 'flowhunt';

const instance: ImportantEventCountriesResponse = {
    countries,
    status,
    fetched_at,
    stale_age_seconds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
