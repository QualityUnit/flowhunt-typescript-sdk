# AmICitedEshopSettingsResponse

A domain\'s reporting currency, clock and rate map.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reporting_currency_code** | **string** |  | [default to undefined]
**reporting_timezone** | **string** | IANA zone the shop\&#39;s day-and-hour reports are read in. Stored timestamps stay UTC; this decides only the hour a mart groups on, so changing it rebuilds partitions rather than re-importing. | [optional] [default to 'UTC']
**store_customer_identity** | **boolean** | False means the importer stores no email, name or address for this shop -- a customer is an HMAC and nothing else. Stored as a decision rather than inferred from whether personal data exists, because \&#39;we have none\&#39; and \&#39;we agreed to collect none\&#39; look identical in the data and are not the same fact. | [optional] [default to false]
**fx_rates** | **{ [key: string]: number; }** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopSettingsResponse } from 'flowhunt';

const instance: AmICitedEshopSettingsResponse = {
    reporting_currency_code,
    reporting_timezone,
    store_customer_identity,
    fx_rates,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
