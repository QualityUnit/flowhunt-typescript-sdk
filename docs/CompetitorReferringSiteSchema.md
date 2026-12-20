# CompetitorReferringSiteSchema

A site linking to the competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [default to undefined]
**backlinks** | **number** |  | [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**spam_score** | **number** |  | [optional] [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**links_to_us** | **boolean** | The site links to the domain too | [default to undefined]
**change** | **string** |  | [optional] [default to undefined]
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorReferringSiteSchema } from 'flowhunt';

const instance: CompetitorReferringSiteSchema = {
    domain,
    backlinks,
    rank,
    spam_score,
    first_seen,
    links_to_us,
    change,
    partner,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
