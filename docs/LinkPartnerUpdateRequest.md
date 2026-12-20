# LinkPartnerUpdateRequest

Changes to a partner; send an empty string to clear an optional field.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [optional] [default to undefined]
**email** | **string** |  | [optional] [default to undefined]
**company** | **string** |  | [optional] [default to undefined]
**website** | **string** |  | [optional] [default to undefined]
**linkedin** | **string** |  | [optional] [default to undefined]
**x** | **string** |  | [optional] [default to undefined]
**phone** | **string** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**offered_domains** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**domain_prices** | [**{ [key: string]: LinkPartnerUpdateRequestDomainPricesValue; }**](LinkPartnerUpdateRequestDomainPricesValue.md) |  | [optional] [default to undefined]
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) |  | [optional] [default to undefined]
**next_follow_up_on** | **string** |  | [optional] [default to undefined]
**published** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerUpdateRequest } from 'flowhunt';

const instance: LinkPartnerUpdateRequest = {
    name,
    email,
    company,
    website,
    linkedin,
    x,
    phone,
    note,
    offered_domains,
    domain_prices,
    stage,
    next_follow_up_on,
    published,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
