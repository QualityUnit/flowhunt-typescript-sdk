# AmICitedEshopOrderMixResponse

How orders divide by status, buyer type, sequence and channel.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**statuses** | [**Array&lt;AmICitedEshopOrderStatus&gt;**](AmICitedEshopOrderStatus.md) |  | [default to undefined]
**comparison_statuses** | [**Array&lt;AmICitedEshopOrderStatus&gt;**](AmICitedEshopOrderStatus.md) | The same status table over the baseline window, empty when the reader turned comparison off. Match rows on &#x60;order_status_raw&#x60;; a status missing here is new in this window. | [optional] [default to undefined]
**buyer_types** | [**Array&lt;AmICitedEshopBuyerType&gt;**](AmICitedEshopBuyerType.md) |  | [default to undefined]
**sequence** | [**Array&lt;AmICitedEshopOrderSequence&gt;**](AmICitedEshopOrderSequence.md) |  | [default to undefined]
**expense_source_by_month** | [**Array&lt;AmICitedEshopExpenseSourceMonth&gt;**](AmICitedEshopExpenseSourceMonth.md) |  | [default to undefined]
**covered_micros** | **number** |  | [default to undefined]
**assumed_micros** | **number** |  | [default to undefined]
**covered_share** | **number** |  | [default to undefined]
**payment_methods** | [**Array&lt;AmICitedEshopPaymentMethod&gt;**](AmICitedEshopPaymentMethod.md) |  | [default to undefined]
**currencies** | [**Array&lt;AmICitedEshopCurrency&gt;**](AmICitedEshopCurrency.md) |  | [default to undefined]
**carriers** | [**Array&lt;AmICitedEshopCarrier&gt;**](AmICitedEshopCarrier.md) |  | [default to undefined]
**refund_proxy_by_month** | [**Array&lt;AmICitedEshopRefundProxyMonth&gt;**](AmICitedEshopRefundProxyMonth.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**min_orders_for_confidence** | **number** | Shown in the UI, so the B2B/B2C confidence guardrail is stated rather than implied. | [default to undefined]
**stuck_after_days** | **number** | How many days an open order waits before it counts as stuck, measured to the end of the window. | [default to undefined]

## Example

```typescript
import { AmICitedEshopOrderMixResponse } from 'flowhunt';

const instance: AmICitedEshopOrderMixResponse = {
    statuses,
    comparison_statuses,
    buyer_types,
    sequence,
    expense_source_by_month,
    covered_micros,
    assumed_micros,
    covered_share,
    payment_methods,
    currencies,
    carriers,
    refund_proxy_by_month,
    currency_code,
    min_orders_for_confidence,
    stuck_after_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
