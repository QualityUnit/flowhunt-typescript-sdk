# LinkPartnerCurrenciesResponse

The currencies a domain price may be quoted in (#11375).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currencies** | **Array&lt;string&gt;** | ISO 4217 codes, alphabetical | [optional] [default to undefined]
**rates** | **{ [key: string]: number; }** | Units of each currency one euro buys; EUR is 1 | [optional] [default to undefined]
**rate_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerCurrenciesResponse } from 'flowhunt';

const instance: LinkPartnerCurrenciesResponse = {
    currencies,
    rates,
    rate_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
