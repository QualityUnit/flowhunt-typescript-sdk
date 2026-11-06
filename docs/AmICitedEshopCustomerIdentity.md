# AmICitedEshopCustomerIdentity

Who this customer is now, by pseudonym.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customer_key** | **string** |  | [default to undefined]
**segment** | **string** | Empty when the segment mart has not seen this customer yet -- a customer imported since the last whole-table refresh has orders but no standing. | [default to undefined]
**recency_days** | **number** |  | [default to undefined]
**frequency** | **number** |  | [default to undefined]
**monetary_micros** | **number** |  | [default to undefined]
**contribution_micros** | **number** |  | [default to undefined]
**first_order_date** | **string** |  | [default to undefined]
**last_order_date** | **string** |  | [default to undefined]
**first_product_key** | **string** |  | [default to undefined]
**email** | **string** | The mask for an anonymised shop, empty for an order imported before the shop was asked -- three states, not two. | [optional] [default to '']
**name** | **string** | What to title a page with: a company\&#39;s own name, or a person\&#39;s parts joined. | [optional] [default to '']
**first_name** | **string** |  | [optional] [default to '']
**last_name** | **string** |  | [optional] [default to '']
**aov_micros** | **number** |  | [default to undefined]
**contribution_margin** | **number** |  | [default to undefined]
**lifespan_days** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomerIdentity } from 'flowhunt';

const instance: AmICitedEshopCustomerIdentity = {
    customer_key,
    segment,
    recency_days,
    frequency,
    monetary_micros,
    contribution_micros,
    first_order_date,
    last_order_date,
    first_product_key,
    email,
    name,
    first_name,
    last_name,
    aov_micros,
    contribution_margin,
    lifespan_days,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
