# ImportantEventsResponse

Every matching event in the requested window, plus per-slice coverage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**requested_country_codes** | **Array&lt;string&gt;** |  | [default to undefined]
**events** | [**Array&lt;ImportantEventSchema&gt;**](ImportantEventSchema.md) |  | [default to undefined]
**partial** | **boolean** |  | [default to undefined]
**coverage** | [**Array&lt;ImportantEventsCoverageEntrySchema&gt;**](ImportantEventsCoverageEntrySchema.md) |  | [default to undefined]

## Example

```typescript
import { ImportantEventsResponse } from 'flowhunt';

const instance: ImportantEventsResponse = {
    start_date,
    end_date,
    requested_country_codes,
    events,
    partial,
    coverage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
