# LinkedInConversionsResponse

Carry conversion tracking state and selected-window performance.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**conversions_tracked** | **boolean** |  | [default to undefined]
**leads_tracked** | **boolean** |  | [default to undefined]
**conversion_split_tracked** | **boolean** |  | [default to undefined]
**days** | [**Array&lt;LinkedInConversionsDayResponse&gt;**](LinkedInConversionsDayResponse.md) |  | [default to undefined]
**groups** | [**Array&lt;LinkedInConversionsGroupResponse&gt;**](LinkedInConversionsGroupResponse.md) |  | [default to undefined]
**totals** | [**LinkedInConversionsMetricsResponse**](LinkedInConversionsMetricsResponse.md) |  | [default to undefined]
**window_totals** | [**ComparisonResponseDictStrUnionIntFloatNoneType**](ComparisonResponseDictStrUnionIntFloatNoneType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkedInConversionsResponse } from 'flowhunt';

const instance: LinkedInConversionsResponse = {
    filter_options,
    availability_reason,
    currency_code,
    conversions_tracked,
    leads_tracked,
    conversion_split_tracked,
    days,
    groups,
    totals,
    window_totals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
