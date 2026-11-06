# AmICitedEshopRetentionResponse

The retention group for one domain and cohort window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohorts** | [**Array&lt;AmICitedEshopCohortCell&gt;**](AmICitedEshopCohortCell.md) |  | [default to undefined]
**mature_retention** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) | Size-weighted retention per month-since, mature cohorts only. | [default to undefined]
**mature_cohorts** | [**Array&lt;AmICitedEshopCohortCell&gt;**](AmICitedEshopCohortCell.md) | Completed cohort periods. Younger periods are absent. | [default to undefined]
**mature_observations** | **{ [key: string]: number; }** |  | [default to undefined]
**mature_has_enough_data** | **{ [key: string]: boolean; }** |  | [default to undefined]
**segments** | [**Array&lt;AmICitedEshopSegmentTotals&gt;**](AmICitedEshopSegmentTotals.md) |  | [default to undefined]
**top_customers** | [**Array&lt;AmICitedEshopTopCustomer&gt;**](AmICitedEshopTopCustomer.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**observation_start** | **string** |  | [default to undefined]
**observation_end** | **string** |  | [default to undefined]
**maturity_rule** | **string** |  | [default to undefined]
**mature_cohort_age_days** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopRetentionResponse } from 'flowhunt';

const instance: AmICitedEshopRetentionResponse = {
    cohorts,
    mature_retention,
    mature_cohorts,
    mature_observations,
    mature_has_enough_data,
    segments,
    top_customers,
    currency_code,
    observation_start,
    observation_end,
    maturity_rule,
    mature_cohort_age_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
