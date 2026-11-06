# CustomerRedactPayload

Body of Shopify\'s ``customers/redact`` compliance webhook.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shop_id** | **number** |  | [default to undefined]
**shop_domain** | **string** |  | [default to undefined]
**customer** | **{ [key: string]: any; }** |  | [optional] [default to undefined]
**orders_to_redact** | **Array&lt;number | null&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CustomerRedactPayload } from 'flowhunt';

const instance: CustomerRedactPayload = {
    shop_id,
    shop_domain,
    customer,
    orders_to_redact,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
