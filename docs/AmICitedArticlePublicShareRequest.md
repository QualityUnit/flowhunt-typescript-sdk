# AmICitedArticlePublicShareRequest

Request body toggling public-share consent for an article.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **boolean** | When true, mint (or keep) a public-share token; when false, revoke consent and clear the token. | [default to undefined]

## Example

```typescript
import { AmICitedArticlePublicShareRequest } from 'flowhunt';

const instance: AmICitedArticlePublicShareRequest = {
    enabled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
