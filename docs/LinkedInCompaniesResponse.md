# LinkedInCompaniesResponse

Carry the LinkedIn company engagement ledger.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInCompanyRowResponse&gt;**](LinkedInCompanyRowResponse.md) |  | [default to undefined]
**totals** | [**LinkedInCompanyTotalsResponse**](LinkedInCompanyTotalsResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInCompaniesResponse } from 'flowhunt';

const instance: LinkedInCompaniesResponse = {
    filter_options,
    availability_reason,
    currency_code,
    rows,
    totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
