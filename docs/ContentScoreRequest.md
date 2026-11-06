# ContentScoreRequest

Score one page or draft for one keyword in one market.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** | The search query to rank for, as a searcher types it. | [default to undefined]
**country** | **string** | ISO 3166-1 alpha-2 market, e.g. US, SK, DE. | [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**html** | **string** |  | [optional] [default to undefined]
**article_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ContentScoreRequest } from 'flowhunt';

const instance: ContentScoreRequest = {
    keyword,
    country,
    url,
    html,
    article_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
