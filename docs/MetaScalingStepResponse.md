# MetaScalingStepResponse

One material spend increase, and what followed it.  `status` says whether the step can be judged at all: a step whose follow-up window has not elapsed is `too_recent`, not a step that achieved nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**step_date** | **string** |  | [default to undefined]
**before_spend_micros** | **number** |  | [default to undefined]
**after_spend_micros** | **number** |  | [default to undefined]
**spend_change_ratio** | **number** |  | [default to undefined]
**history_days** | **number** |  | [default to undefined]
**followup_days** | **number** |  | [default to undefined]
**before_realized_orders_per_day** | **number** |  | [default to undefined]
**after_realized_orders_per_day** | **number** |  | [default to undefined]
**before_new_customers_per_day** | **number** |  | [default to undefined]
**after_new_customers_per_day** | **number** |  | [default to undefined]
**realized_order_change** | **number** |  | [default to undefined]
**new_customer_change** | **number** |  | [default to undefined]
**status** | **string** |  | [default to undefined]

## Example

```typescript
import { MetaScalingStepResponse } from 'flowhunt';

const instance: MetaScalingStepResponse = {
    step_date,
    before_spend_micros,
    after_spend_micros,
    spend_change_ratio,
    history_days,
    followup_days,
    before_realized_orders_per_day,
    after_realized_orders_per_day,
    before_new_customers_per_day,
    after_new_customers_per_day,
    realized_order_change,
    new_customer_change,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
