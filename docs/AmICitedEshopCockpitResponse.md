# AmICitedEshopCockpitResponse

What moved profit over thirty days, and what to do next.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**drivers** | [**Array&lt;AmICitedEshopProfitDriver&gt;**](AmICitedEshopProfitDriver.md) |  | [default to undefined]
**missing_components** | **Array&lt;string&gt;** |  | [default to undefined]
**residual_micros** | **number** |  | [default to undefined]
**total_change_micros** | **number** |  | [default to undefined]
**previous_profit_micros** | **number** |  | [default to undefined]
**current_profit_micros** | **number** |  | [default to undefined]
**observation_count** | **number** |  | [default to undefined]
**actions** | [**Array&lt;AmICitedEshopNextAction&gt;**](AmICitedEshopNextAction.md) | Only rules that fired; a healthy shop is given nothing to do. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**profit_windows** | [**Array&lt;AmICitedEshopProfitWindow&gt;**](AmICitedEshopProfitWindow.md) |  | [default to undefined]
**plan** | [**AmICitedEshopProfitPlanComparison**](AmICitedEshopProfitPlanComparison.md) |  | [default to undefined]
**fixed_overhead_per_day_micros** | **number** |  | [default to undefined]
**fixed_overhead_per_day_basis** | **string** |  | [optional] [default to undefined]
**credit_note_gross_micros** | **number** |  | [default to undefined]
**credit_note_gross_unavailable_reason** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCockpitResponse } from 'flowhunt';

const instance: AmICitedEshopCockpitResponse = {
    drivers,
    missing_components,
    residual_micros,
    total_change_micros,
    previous_profit_micros,
    current_profit_micros,
    observation_count,
    actions,
    currency_code,
    profit_windows,
    plan,
    fixed_overhead_per_day_micros,
    fixed_overhead_per_day_basis,
    credit_note_gross_micros,
    credit_note_gross_unavailable_reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
