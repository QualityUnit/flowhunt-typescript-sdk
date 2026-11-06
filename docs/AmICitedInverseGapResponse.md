# AmICitedInverseGapResponse

Our cited URLs that rank poorly or not at all.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedCitationGapDateRangeResponse**](AmICitedCitationGapDateRangeResponse.md) |  | [optional] [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**thresholds** | [**AmICitedInverseGapThresholdsResponse**](AmICitedInverseGapThresholdsResponse.md) |  | [default to undefined]
**independence_note** | **string** |  | [default to undefined]
**items** | [**Array&lt;AmICitedInverseGapRowResponse&gt;**](AmICitedInverseGapRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**sampled** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedInverseGapResponse } from 'flowhunt';

const instance: AmICitedInverseGapResponse = {
    date_range,
    comparison_date_range,
    platforms,
    thresholds,
    independence_note,
    items,
    total,
    sampled,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
