# CompetitorGapRowSchema

A site linking to the competitors and not to the domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [default to undefined]
**rank** | **number** |  | [optional] [default to undefined]
**spam_score** | **number** |  | [optional] [default to undefined]
**domain_rank** | **number** |  | [optional] [default to undefined]
**domain_spam_score** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**organic_etv** | **number** |  | [optional] [default to undefined]
**organic_keywords** | **number** |  | [optional] [default to undefined]
**competitors** | [**Array&lt;GapCompetitorSchema&gt;**](GapCompetitorSchema.md) |  | [optional] [default to undefined]
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorGapRowSchema } from 'flowhunt';

const instance: CompetitorGapRowSchema = {
    domain,
    rank,
    spam_score,
    domain_rank,
    domain_spam_score,
    referring_domains,
    backlinks,
    organic_etv,
    organic_keywords,
    competitors,
    partner,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
