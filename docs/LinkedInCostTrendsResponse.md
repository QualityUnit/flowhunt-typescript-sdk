# LinkedInCostTrendsResponse

Carry monthly LinkedIn cost indices and isolated FX movement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**account_currency_code** | **string** |  | [default to undefined]
**months** | [**Array&lt;LinkedInCostTrendMonthResponse&gt;**](LinkedInCostTrendMonthResponse.md) |  | [default to undefined]
**base_month** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInCostTrendsResponse } from 'flowhunt';

const instance: LinkedInCostTrendsResponse = {
    filter_options,
    availability_reason,
    currency_code,
    account_currency_code,
    months,
    base_month,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
