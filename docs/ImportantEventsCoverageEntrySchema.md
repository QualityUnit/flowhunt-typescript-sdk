# ImportantEventsCoverageEntrySchema

How one requested slice (provider/country/year) was answered.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source** | [**ImportantEventSource**](ImportantEventSource.md) |  | [default to undefined]
**country_code** | **string** |  | [default to undefined]
**year** | **number** |  | [default to undefined]
**status** | [**ImportantEventsCoverageStatus**](ImportantEventsCoverageStatus.md) |  | [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**stale_age_seconds** | **number** |  | [default to undefined]
**error_code** | **string** |  | [default to undefined]

## Example

```typescript
import { ImportantEventsCoverageEntrySchema } from 'flowhunt';

const instance: ImportantEventsCoverageEntrySchema = {
    source,
    country_code,
    year,
    status,
    fetched_at,
    stale_age_seconds,
    error_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
