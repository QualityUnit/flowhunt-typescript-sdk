# ReferringDomainsOverviewResponse

Serialize authority totals and monthly history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**availability** | [**MetricAvailability**](MetricAvailability.md) |  | [default to undefined]
**current** | **number** |  | [optional] [default to undefined]
**previous** | **number** |  | [optional] [default to undefined]
**delta_percent** | **number** |  | [optional] [default to undefined]
**monthly** | [**Array&lt;DailyValueResponse&gt;**](DailyValueResponse.md) |  | [optional] [default to undefined]
**authority_score** | **number** |  | [optional] [default to undefined]
**authority_snapshot_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { ReferringDomainsOverviewResponse } from 'flowhunt';

const instance: ReferringDomainsOverviewResponse = {
    availability,
    current,
    previous,
    delta_percent,
    monthly,
    authority_score,
    authority_snapshot_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
