# EshopRevenueOverviewResponse

Serialize current and prior revenue as separate currency buckets.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**current** | [**Array&lt;CurrencyValueResponse&gt;**](CurrencyValueResponse.md) |  | [optional] [default to undefined]
**previous** | [**Array&lt;CurrencyValueResponse&gt;**](CurrencyValueResponse.md) |  | [optional] [default to undefined]
**current_start** | **string** |  | [optional] [default to undefined]
**current_end** | **string** |  | [optional] [default to undefined]
**previous_start** | **string** |  | [optional] [default to undefined]
**previous_end** | **string** |  | [optional] [default to undefined]
**current_complete** | **boolean** |  | [optional] [default to false]
**previous_complete** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { EshopRevenueOverviewResponse } from 'flowhunt';

const instance: EshopRevenueOverviewResponse = {
    availability,
    current,
    previous,
    current_start,
    current_end,
    previous_start,
    previous_end,
    current_complete,
    previous_complete,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
