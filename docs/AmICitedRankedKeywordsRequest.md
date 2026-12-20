# AmICitedRankedKeywordsRequest

Request body to fetch the keywords a URL ranks for in Google organic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** | URL (or domain) to analyze | [default to undefined]
**country** | **string** | ISO alpha-2 tracking country | [optional] [default to 'US']
**limit** | **number** | Maximum number of ranked keywords to return | [optional] [default to 100]
**transactional_domain** | **boolean** | Find transactional organic keywords across the domain | [optional] [default to false]

## Example

```typescript
import { AmICitedRankedKeywordsRequest } from 'flowhunt';

const instance: AmICitedRankedKeywordsRequest = {
    url,
    country,
    limit,
    transactional_domain,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
