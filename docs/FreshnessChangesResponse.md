# FreshnessChangesResponse

A page of URL changes for one host-day.  ``total`` is what is *stored* for the day (capped per host-day); the exact counts live on the daily row, which is why the UI says \"first N of M\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**day** | **string** |  | [default to undefined]
**event** | **string** |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]
**events** | [**Array&lt;FreshnessUrlEventSchema&gt;**](FreshnessUrlEventSchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessChangesResponse } from 'flowhunt';

const instance: FreshnessChangesResponse = {
    host,
    day,
    event,
    total,
    limit,
    offset,
    events,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
