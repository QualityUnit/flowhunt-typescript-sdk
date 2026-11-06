# AmICitedEshopCurrencyResponse

One currency, its recent published series, and the domain\'s own rate.  ``latest_rate`` and ``history`` are the ECB\'s orientation — units of this currency per euro. ``override_rate`` is the opposite direction, into the reporting currency, because that is the direction the importer applies it in. Rates leave as floats rather than micros: unlike money they are ratios a screen plots, and no cent is being counted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency_code** | **string** |  | [default to undefined]
**latest_rate** | **number** |  | [default to undefined]
**latest_rate_date** | **string** |  | [default to undefined]
**history** | [**Array&lt;AmICitedEshopCurrencyRatePointResponse&gt;**](AmICitedEshopCurrencyRatePointResponse.md) |  | [default to undefined]
**override_rate** | **number** |  | [default to undefined]
**is_reporting_currency** | **boolean** |  | [default to undefined]
**comparison_rate** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCurrencyResponse } from 'flowhunt';

const instance: AmICitedEshopCurrencyResponse = {
    currency_code,
    latest_rate,
    latest_rate_date,
    history,
    override_rate,
    is_reporting_currency,
    comparison_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
