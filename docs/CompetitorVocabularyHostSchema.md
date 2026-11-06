# CompetitorVocabularyHostSchema

Latest stored sitemap-vocabulary state for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**day** | **string** |  | [optional] [default to undefined]
**url_total** | **number** |  | [default to undefined]
**terms_stored** | **number** |  | [default to undefined]
**terms_truncated** | **boolean** |  | [default to undefined]
**observed_since** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorVocabularyHostSchema } from 'flowhunt';

const instance: CompetitorVocabularyHostSchema = {
    host,
    is_own_domain,
    has_data,
    day,
    url_total,
    terms_stored,
    terms_truncated,
    observed_since,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
