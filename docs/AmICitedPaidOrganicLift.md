# AmICitedPaidOrganicLift

Guarded association report that explicitly avoids a causal verdict.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**available** | **boolean** |  | [default to undefined]
**unavailable_reason** | **string** |  | [default to undefined]
**minimum_days** | **number** |  | [default to undefined]
**verdict_available** | **boolean** |  | [default to undefined]
**verdict_reason** | **string** |  | [default to undefined]
**strongest_lag_days** | **number** |  | [default to undefined]
**strongest_correlation** | **number** |  | [default to undefined]
**association_only** | **boolean** | Always true: correlations are associations, never causal claims. | [default to undefined]
**confounders** | **Array&lt;string&gt;** |  | [default to undefined]
**series** | [**Array&lt;AmICitedOrganicLiftDay&gt;**](AmICitedOrganicLiftDay.md) |  | [default to undefined]
**lags** | [**Array&lt;AmICitedLagAssociation&gt;**](AmICitedLagAssociation.md) |  | [default to undefined]
**channel_associations** | [**Array&lt;AmICitedChannelLiftAssociation&gt;**](AmICitedChannelLiftAssociation.md) | Per paid channel, its daily paid clicks against organic clicks. | [default to undefined]

## Example

```typescript
import { AmICitedPaidOrganicLift } from 'flowhunt';

const instance: AmICitedPaidOrganicLift = {
    available,
    unavailable_reason,
    minimum_days,
    verdict_available,
    verdict_reason,
    strongest_lag_days,
    strongest_correlation,
    association_only,
    confounders,
    series,
    lags,
    channel_associations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
