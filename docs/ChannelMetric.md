# ChannelMetric

Posterior contribution and unit-correct economics for one channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** |  | [default to undefined]
**source** | [**MmmChannelSource**](MmmChannelSource.md) |  | [optional] [default to undefined]
**activity_unit** | **string** |  | [optional] [default to 'impressions']
**controllable** | **boolean** |  | [optional] [default to true]
**spend_micros** | **number** |  | [optional] [default to undefined]
**incremental_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [default to undefined]
**roi** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]
**cost_per_outcome** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]
**contribution_profit_micros** | [**CredibleInterval**](CredibleInterval.md) |  | [optional] [default to undefined]
**cost_coverage_ratio** | **number** |  | [default to undefined]

## Example

```typescript
import { ChannelMetric } from 'flowhunt';

const instance: ChannelMetric = {
    channel,
    source,
    activity_unit,
    controllable,
    spend_micros,
    incremental_outcome,
    roi,
    cost_per_outcome,
    contribution_profit_micros,
    cost_coverage_ratio,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
