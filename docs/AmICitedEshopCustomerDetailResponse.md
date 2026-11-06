# AmICitedEshopCustomerDetailResponse

One customer\'s whole story.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**identity** | [**AmICitedEshopCustomerIdentity**](AmICitedEshopCustomerIdentity.md) |  | [default to undefined]
**ranking** | [**AmICitedEshopCustomerRanking**](AmICitedEshopCustomerRanking.md) |  | [default to undefined]
**cadence** | [**AmICitedEshopCustomerCadence**](AmICitedEshopCustomerCadence.md) |  | [default to undefined]
**days** | [**Array&lt;AmICitedEshopCustomerDay&gt;**](AmICitedEshopCustomerDay.md) |  | [default to undefined]
**orders** | [**Array&lt;AmICitedEshopCustomerOrder&gt;**](AmICitedEshopCustomerOrder.md) |  | [default to undefined]
**products** | [**Array&lt;AmICitedEshopCustomerProduct&gt;**](AmICitedEshopCustomerProduct.md) |  | [default to undefined]
**payment_habits** | [**Array&lt;AmICitedEshopCustomerHabit&gt;**](AmICitedEshopCustomerHabit.md) |  | [default to undefined]
**carrier_habits** | [**Array&lt;AmICitedEshopCustomerHabit&gt;**](AmICitedEshopCustomerHabit.md) |  | [default to undefined]
**country_habits** | [**Array&lt;AmICitedEshopCustomerHabit&gt;**](AmICitedEshopCustomerHabit.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**order_limit** | **number** | Maximum orders carried in this page. | [default to undefined]
**order_offset** | **number** | Orders skipped before this page. | [default to undefined]
**order_total** | **number** | All matching orders across every page. | [default to undefined]
**product_limit** | **number** | Maximum products carried in this page. | [default to undefined]
**product_offset** | **number** | Products skipped before this page. | [default to undefined]
**product_total** | **number** | All matching products across every page. | [default to undefined]
**min_orders_for_cadence** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomerDetailResponse } from 'flowhunt';

const instance: AmICitedEshopCustomerDetailResponse = {
    identity,
    ranking,
    cadence,
    days,
    orders,
    products,
    payment_habits,
    carrier_habits,
    country_habits,
    currency_code,
    order_limit,
    order_offset,
    order_total,
    product_limit,
    product_offset,
    product_total,
    min_orders_for_cadence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
