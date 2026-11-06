# AmICitedNGramsResponse

The window\'s phrases, the word graph, and what both were computed from.  Deliberately does not echo the channel, width or window back: the request carried all three, and a field nothing renders is a field nothing keeps honest.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms_analysed** | **number** |  | [default to undefined]
**truncated** | **boolean** |  | [default to undefined]
**min_usage_count** | **number** |  | [default to undefined]
**graph** | [**AmICitedNGramGraphResponse**](AmICitedNGramGraphResponse.md) |  | [default to undefined]
**ngrams** | [**Array&lt;AmICitedNGramRowResponse&gt;**](AmICitedNGramRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedNGramsResponse } from 'flowhunt';

const instance: AmICitedNGramsResponse = {
    terms_analysed,
    truncated,
    min_usage_count,
    graph,
    ngrams,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
