# LinkedInWeekdayResponse

Carry ISO weekday delivery and conversion performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInWeekdayRowResponse&gt;**](LinkedInWeekdayRowResponse.md) |  | [default to undefined]
**totals** | [**LinkedInWeekdayTotalsResponse**](LinkedInWeekdayTotalsResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInWeekdayResponse } from 'flowhunt';

const instance: LinkedInWeekdayResponse = {
    filter_options,
    availability_reason,
    currency_code,
    rows,
    totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
