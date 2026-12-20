# LinkPartnerOfferedDomainSchema

One offered domain with its latest canonical DataForSEO snapshot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [default to undefined]
**domain_rank** | **number** |  | [optional] [default to undefined]
**spam_score** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**new_referring_domains** | **number** |  | [optional] [default to undefined]
**lost_referring_domains** | **number** |  | [optional] [default to undefined]
**snapshot_date** | **string** |  | [optional] [default to undefined]
**outgoing_links** | **number** |  | [optional] [default to undefined]
**incoming_links** | **number** |  | [optional] [default to undefined]
**risk** | [**LinkRiskSchema**](LinkRiskSchema.md) |  | [optional] [default to undefined]
**organic_traffic** | **number** |  | [optional] [default to undefined]
**referring_main_domains** | **number** |  | [optional] [default to undefined]
**referring_subnets** | **number** |  | [optional] [default to undefined]
**price_amount** | **number** |  | [optional] [default to undefined]
**price_currency** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerOfferedDomainSchema } from 'flowhunt';

const instance: LinkPartnerOfferedDomainSchema = {
    domain,
    domain_rank,
    spam_score,
    referring_domains,
    backlinks,
    new_referring_domains,
    lost_referring_domains,
    snapshot_date,
    outgoing_links,
    incoming_links,
    risk,
    organic_traffic,
    referring_main_domains,
    referring_subnets,
    price_amount,
    price_currency,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
