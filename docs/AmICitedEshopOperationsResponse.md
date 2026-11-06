# AmICitedEshopOperationsResponse

How much of the suite\'s margin is measured, and what would improve it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**coverage_by_day** | [**Array&lt;AmICitedEshopCoverageDay&gt;**](AmICitedEshopCoverageDay.md) |  | [default to undefined]
**covered_micros** | **number** |  | [default to undefined]
**assumed_micros** | **number** |  | [default to undefined]
**covered_share** | **number** |  | [default to undefined]
**missing_cost_products** | [**Array&lt;AmICitedEshopMissingCostProduct&gt;**](AmICitedEshopMissingCostProduct.md) | Complete, not top-N — a truncated work list reads as finished. | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**carrier_returns** | [**Array&lt;AmICitedEshopCarrierReturn&gt;**](AmICitedEshopCarrierReturn.md) |  | [optional] [default to undefined]
**status_refund_proxy** | [**Array&lt;AmICitedEshopStatusRefundProxy&gt;**](AmICitedEshopStatusRefundProxy.md) |  | [optional] [default to undefined]
**expense_source_mix** | [**Array&lt;AmICitedEshopExpenseSource&gt;**](AmICitedEshopExpenseSource.md) |  | [optional] [default to undefined]
**lifecycle** | [**AmICitedEshopLifecycleSummary**](AmICitedEshopLifecycleSummary.md) |  | [default to undefined]
**promotions** | [**AmICitedEshopPromotionsReport**](AmICitedEshopPromotionsReport.md) |  | [default to undefined]
**assertions** | [**Array&lt;AmICitedEshopDataAssertion&gt;**](AmICitedEshopDataAssertion.md) |  | [default to undefined]
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedEshopOperationsResponse } from 'flowhunt';

const instance: AmICitedEshopOperationsResponse = {
    coverage_by_day,
    covered_micros,
    assumed_micros,
    covered_share,
    missing_cost_products,
    currency_code,
    carrier_returns,
    status_refund_proxy,
    expense_source_mix,
    lifecycle,
    promotions,
    assertions,
    health,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
