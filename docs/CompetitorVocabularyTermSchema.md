# CompetitorVocabularyTermSchema

One path term compared against the customer\'s own host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **string** |  | [default to undefined]
**words** | **number** |  | [default to undefined]
**own_url_count** | **number** |  | [optional] [default to undefined]
**own_share** | **number** |  | [optional] [default to undefined]
**competitor_hosts** | **number** |  | [default to undefined]
**top_host** | **string** |  | [default to undefined]
**top_url_count** | **number** |  | [default to undefined]
**top_share** | **number** |  | [default to undefined]
**share_delta** | **number** |  | [default to undefined]
**is_gap** | **boolean** |  | [default to undefined]
**hosts** | [**Array&lt;CompetitorVocabularyTermHostSchema&gt;**](CompetitorVocabularyTermHostSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorVocabularyTermSchema } from 'flowhunt';

const instance: CompetitorVocabularyTermSchema = {
    term,
    words,
    own_url_count,
    own_share,
    competitor_hosts,
    top_host,
    top_url_count,
    top_share,
    share_delta,
    is_gap,
    hosts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
