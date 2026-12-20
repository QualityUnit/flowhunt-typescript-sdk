# LinkPartnerSpendSchema

A partner\'s spend in one currency (#11252).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**currency** | **string** |  | [default to undefined]
**spend** | **number** |  | [default to undefined]
**priced_links** | **number** |  | [default to undefined]
**priced_live_links** | **number** |  | [default to undefined]
**cost_per_live_link** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerSpendSchema } from 'flowhunt';

const instance: LinkPartnerSpendSchema = {
    currency,
    spend,
    priced_links,
    priced_live_links,
    cost_per_live_link,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
