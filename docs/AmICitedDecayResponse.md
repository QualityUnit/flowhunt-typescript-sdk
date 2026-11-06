# AmICitedDecayResponse

The click change between two periods, attributed and reconciled.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**altitude** | [**DecayAltitude**](DecayAltitude.md) |  | [default to undefined]
**direction** | [**DecayDirection**](DecayDirection.md) |  | [default to undefined]
**current_period** | [**AmICitedDecayPeriodResponse**](AmICitedDecayPeriodResponse.md) |  | [default to undefined]
**prior_period** | [**AmICitedDecayPeriodResponse**](AmICitedDecayPeriodResponse.md) |  | [default to undefined]
**delta_clicks** | **number** |  | [default to undefined]
**totals** | [**AmICitedDecayTotalsResponse**](AmICitedDecayTotalsResponse.md) |  | [default to undefined]
**loss_split** | [**AmICitedDecaySplitResponse**](AmICitedDecaySplitResponse.md) |  | [default to undefined]
**gain_split** | [**AmICitedDecaySplitResponse**](AmICitedDecaySplitResponse.md) |  | [default to undefined]
**rows** | [**Array&lt;AmICitedDecayRowResponse&gt;**](AmICitedDecayRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**ctr_by_rank** | [**Array&lt;AmICitedDecayRankPointResponse&gt;**](AmICitedDecayRankPointResponse.md) |  | [optional] [default to undefined]
**curve** | [**AmICitedDecayCurveResponse**](AmICitedDecayCurveResponse.md) |  | [default to undefined]
**warnings** | [**Array&lt;DecayWarning&gt;**](DecayWarning.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDecayResponse } from 'flowhunt';

const instance: AmICitedDecayResponse = {
    altitude,
    direction,
    current_period,
    prior_period,
    delta_clicks,
    totals,
    loss_split,
    gain_split,
    rows,
    total,
    ctr_by_rank,
    curve,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
