# AmICitedAuthorityPositionsResponse

AI-citation positions against host authority, and the rivals\' counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedAuthorityCorrelationDateRangeResponse**](AmICitedAuthorityCorrelationDateRangeResponse.md) |  | [default to undefined]
**points** | [**Array&lt;AmICitedAuthorityPositionResponse&gt;**](AmICitedAuthorityPositionResponse.md) |  | [optional] [default to undefined]
**hosts** | [**Array&lt;AmICitedAuthorityHostProviderPositionsResponse&gt;**](AmICitedAuthorityHostProviderPositionsResponse.md) |  | [optional] [default to undefined]
**max_points** | **number** |  | [default to undefined]
**competitor_sources** | [**Array&lt;AmICitedCompetitorSourcesResponse&gt;**](AmICitedCompetitorSourcesResponse.md) |  | [optional] [default to undefined]
**tracked_competitors** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedAuthorityPositionsResponse } from 'flowhunt';

const instance: AmICitedAuthorityPositionsResponse = {
    date_range,
    points,
    hosts,
    max_points,
    competitor_sources,
    tracked_competitors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
