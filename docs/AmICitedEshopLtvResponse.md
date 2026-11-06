# AmICitedEshopLtvResponse

What a customer is worth: the curve, the cohorts, and the spread.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**curve** | [**Array&lt;AmICitedEshopLtvCurvePoint&gt;**](AmICitedEshopLtvCurvePoint.md) |  | [default to undefined]
**cohorts** | [**Array&lt;AmICitedEshopLtvCohort&gt;**](AmICitedEshopLtvCohort.md) |  | [default to undefined]
**bands** | [**Array&lt;AmICitedEshopLtvBand&gt;**](AmICitedEshopLtvBand.md) |  | [default to undefined]
**cuts** | [**Array&lt;AmICitedEshopLtvCut&gt;**](AmICitedEshopLtvCut.md) | Lifetime value by how the customer arrived. Value always comes from the same place, so the cuts cannot total to different lifetime values. | [default to undefined]
**lifespans** | [**Array&lt;AmICitedEshopLtvLifespan&gt;**](AmICitedEshopLtvLifespan.md) |  | [default to undefined]
**by_orders** | [**Array&lt;AmICitedEshopLtvByOrders&gt;**](AmICitedEshopLtvByOrders.md) |  | [default to undefined]
**cohort_payback** | [**Array&lt;AmICitedEshopCohortPayback&gt;**](AmICitedEshopCohortPayback.md) |  | [default to undefined]
**value_by_order_sequence** | [**Array&lt;AmICitedEshopValueByOrderSequence&gt;**](AmICitedEshopValueByOrderSequence.md) | Only reached positions. Multi-order days use the day\&#39;s per-order average. | [default to undefined]
**projection** | [**AmICitedEshopLtvProjection**](AmICitedEshopLtvProjection.md) | Labelled an estimate wherever it is shown. Read from every cohort in the lookback, never only the selected window. | [default to undefined]
**customers** | **number** |  | [default to undefined]
**average_ltv_micros** | **number** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**mature_cohort_age_days** | **number** |  | [default to undefined]
**observation_start** | **string** |  | [default to undefined]
**observation_end** | **string** |  | [default to undefined]
**acquisition_cohort_start** | **string** |  | [default to undefined]
**acquisition_cohort_end** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopLtvResponse } from 'flowhunt';

const instance: AmICitedEshopLtvResponse = {
    curve,
    cohorts,
    bands,
    cuts,
    lifespans,
    by_orders,
    cohort_payback,
    value_by_order_sequence,
    projection,
    customers,
    average_ltv_micros,
    currency_code,
    mature_cohort_age_days,
    observation_start,
    observation_end,
    acquisition_cohort_start,
    acquisition_cohort_end,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
