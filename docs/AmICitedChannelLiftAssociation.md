# AmICitedChannelLiftAssociation

One paid channel\'s clicks correlated with later organic clicks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel** | **string** |  | [default to undefined]
**strongest_lag_days** | **number** |  | [default to undefined]
**strongest_correlation** | **number** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**lags** | [**Array&lt;AmICitedLagAssociation&gt;**](AmICitedLagAssociation.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedChannelLiftAssociation } from 'flowhunt';

const instance: AmICitedChannelLiftAssociation = {
    channel,
    strongest_lag_days,
    strongest_correlation,
    unavailable_reason,
    lags,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
