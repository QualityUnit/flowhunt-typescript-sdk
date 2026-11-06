# LosingPagesOverviewResponse

Serialize ranked page losses over a proven comparison window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**current_start** | **string** |  | [optional] [default to undefined]
**current_end** | **string** |  | [optional] [default to undefined]
**previous_start** | **string** |  | [optional] [default to undefined]
**previous_end** | **string** |  | [optional] [default to undefined]
**items** | [**Array&lt;LosingPageOverviewResponse&gt;**](LosingPageOverviewResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LosingPagesOverviewResponse } from 'flowhunt';

const instance: LosingPagesOverviewResponse = {
    availability,
    current_start,
    current_end,
    previous_start,
    previous_end,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
