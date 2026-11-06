# AmICitedInvisibleWinnersResponse

Queries ranking well that the assistants do not cite.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [optional] [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**thresholds** | [**AmICitedInvisibleWinnerThresholdsResponse**](AmICitedInvisibleWinnerThresholdsResponse.md) |  | [default to undefined]
**coverage** | [**AmICitedInvisibleWinnerCoverageResponse**](AmICitedInvisibleWinnerCoverageResponse.md) |  | [default to undefined]
**independence_note** | **string** |  | [default to undefined]
**items** | [**Array&lt;AmICitedInvisibleWinnerRowResponse&gt;**](AmICitedInvisibleWinnerRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**sampled** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedInvisibleWinnersResponse } from 'flowhunt';

const instance: AmICitedInvisibleWinnersResponse = {
    date_range,
    comparison_date_range,
    platforms,
    thresholds,
    coverage,
    independence_note,
    items,
    total,
    sampled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
