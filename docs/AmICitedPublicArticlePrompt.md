# AmICitedPublicArticlePrompt

A tracked prompt an article was generated from (public view).  The query text plus the tracking country and DataForSEO keyword metrics — the \"prompt for which the article was generated\" surfaced on the public view. Metric fields are ``None`` when not yet fetched for the prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  | [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPublicArticlePrompt } from 'flowhunt';

const instance: AmICitedPublicArticlePrompt = {
    query,
    country,
    search_volume,
    cpc,
    competition,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
