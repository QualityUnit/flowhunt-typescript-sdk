# AmICitedCompetitorVocabularyResponse

Scoped host states and ranked URL-path vocabulary.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **string** |  | [default to undefined]
**words** | **number** |  | [default to undefined]
**hosts** | [**Array&lt;CompetitorVocabularyHostSchema&gt;**](CompetitorVocabularyHostSchema.md) |  | [optional] [default to undefined]
**rows** | [**Array&lt;CompetitorVocabularyTermSchema&gt;**](CompetitorVocabularyTermSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCompetitorVocabularyResponse } from 'flowhunt';

const instance: AmICitedCompetitorVocabularyResponse = {
    own_host,
    words,
    hosts,
    rows,
    total,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
