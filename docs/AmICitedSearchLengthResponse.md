# AmICitedSearchLengthResponse

How long the searches were, once their operators came off.  The operators are removed before the words are counted, so a query\'s blocklist is not mistaken for its prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bands** | [**Array&lt;AmICitedSearchLengthRowResponse&gt;**](AmICitedSearchLengthRowResponse.md) |  | [optional] [default to undefined]
**average_words** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedSearchLengthResponse } from 'flowhunt';

const instance: AmICitedSearchLengthResponse = {
    bands,
    average_words,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
