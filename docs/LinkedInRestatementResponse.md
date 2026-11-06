# LinkedInRestatementResponse

Carry LinkedIn import restatement and maturity analysis.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**days** | [**Array&lt;LinkedInRestatementDayResponse&gt;**](LinkedInRestatementDayResponse.md) |  | [default to undefined]
**maturity** | [**Array&lt;LinkedInRestatementMaturityResponse&gt;**](LinkedInRestatementMaturityResponse.md) |  | [default to undefined]
**settle_after_days** | **number** |  | [default to undefined]

## Example

```typescript
import { LinkedInRestatementResponse } from 'flowhunt';

const instance: LinkedInRestatementResponse = {
    filter_options,
    availability_reason,
    currency_code,
    days,
    maturity,
    settle_after_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
