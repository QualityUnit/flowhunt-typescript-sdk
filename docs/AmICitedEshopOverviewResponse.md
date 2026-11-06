# AmICitedEshopOverviewResponse

What a domain\'s eshop reports can currently show, and what is missing.  Every report page reads this before drawing. ``gaps`` is the payload that makes the honest-empty-state rule possible: the reports have several ways to be correct and empty, and this says which one applies instead of leaving a screen full of zeros to be read as a shop with no sales.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**is_connected** | **boolean** |  | [default to undefined]
**platform** | **string** |  | [default to undefined]
**sync_state** | **string** |  | [default to undefined]
**last_success_at** | **string** |  | [default to undefined]
**last_error** | **string** |  | [default to undefined]
**covered_from** | **string** |  | [default to undefined]
**covered_to** | **string** |  | [default to undefined]
**reporting_currency_code** | **string** |  | [default to undefined]
**has_cost_inputs** | **boolean** |  | [default to undefined]
**cost_input_period_count** | **number** |  | [default to undefined]
**product_cost_count** | **number** |  | [default to undefined]
**order_status_count** | **number** |  | [default to undefined]
**unmapped_order_statuses** | **number** |  | [default to undefined]
**payment_method_count** | **number** |  | [default to undefined]
**unmapped_payment_methods** | **number** |  | [default to undefined]
**connected_ad_platforms** | **Array&lt;string&gt;** |  | [default to undefined]
**stores_customer_identity** | **boolean** |  | [default to undefined]
**refunds_available** | **boolean** |  | [default to undefined]
**refunds_unavailable_reason** | **string** |  | [default to undefined]
**gaps** | **Array&lt;string&gt;** |  | [default to undefined]
**blocking_gaps** | **Array&lt;string&gt;** | The subset of gaps that leave every report with nothing real to show. The shell renders these instead of the reports; the rest ride along as warnings on the figures they affect. | [default to undefined]
**is_reportable** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopOverviewResponse } from 'flowhunt';

const instance: AmICitedEshopOverviewResponse = {
    is_connected,
    platform,
    sync_state,
    last_success_at,
    last_error,
    covered_from,
    covered_to,
    reporting_currency_code,
    has_cost_inputs,
    cost_input_period_count,
    product_cost_count,
    order_status_count,
    unmapped_order_statuses,
    payment_method_count,
    unmapped_payment_methods,
    connected_ad_platforms,
    stores_customer_identity,
    refunds_available,
    refunds_unavailable_reason,
    gaps,
    blocking_gaps,
    is_reportable,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
