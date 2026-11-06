# AmICitedArticleListResponse

Paginated list of AmICited articles for a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;AmICitedArticleResponse&gt;**](AmICitedArticleResponse.md) |  | [default to undefined]
**total** | **number** |  | [default to undefined]
**monthly_count** | **number** | Number of articles created this month in the workspace | [default to undefined]

## Example

```typescript
import { AmICitedArticleListResponse } from 'flowhunt';

const instance: AmICitedArticleListResponse = {
    items,
    total,
    monthly_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
