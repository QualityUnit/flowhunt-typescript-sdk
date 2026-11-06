# AmICitedEshopCustomerOrder

One order, as the platform reported it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**order_date** | **string** |  | [default to undefined]
**order_id** | **string** |  | [default to undefined]
**order_status_raw** | **string** |  | [default to undefined]
**payment_method_raw** | **string** |  | [default to undefined]
**shipping_carrier** | **string** |  | [default to undefined]
**customer_country** | **string** |  | [default to undefined]
**customer_city** | **string** |  | [default to undefined]
**item_line_count** | **number** |  | [default to undefined]
**unit_count** | **number** |  | [default to undefined]
**revenue_net_micros** | **number** |  | [default to undefined]
**discount_micros** | **number** |  | [default to undefined]
**payment_fee_micros** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomerOrder } from 'flowhunt';

const instance: AmICitedEshopCustomerOrder = {
    order_date,
    order_id,
    order_status_raw,
    payment_method_raw,
    shipping_carrier,
    customer_country,
    customer_city,
    item_line_count,
    unit_count,
    revenue_net_micros,
    discount_micros,
    payment_fee_micros,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
