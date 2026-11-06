# AmICitedEshopTopCustomer

One customer: what they spent, and who they are where the shop knows.  ``customer_key`` is an HMAC of the email and stays what every figure is keyed on. The identity beside it is the importer\'s fixed mask on an anonymised shop and empty for an order imported before the shop was asked, so a reader can tell a withheld name from a missing one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **string** |  | [default to undefined]
**segment** | **string** |  | [default to undefined]
**orders** | **number** |  | [default to undefined]
**monetary_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**first_order_date** | **string** |  | [default to undefined]
**last_order_date** | **string** |  | [default to undefined]
**recency_days** | **number** |  | [default to undefined]
**customer_email** | **string** |  | [optional] [default to '']
**customer_name** | **string** |  | [optional] [default to '']

## Example

```typescript
import { AmICitedEshopTopCustomer } from 'flowhunt';

const instance: AmICitedEshopTopCustomer = {
    customer_key,
    segment,
    orders,
    monetary_micros,
    contribution_micros,
    first_order_date,
    last_order_date,
    recency_days,
    customer_email,
    customer_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
