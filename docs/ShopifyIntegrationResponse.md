# ShopifyIntegrationResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**shop_url** | **string** |  | [optional] [default to undefined]
**shopify_client_id** | **string** |  | [optional] [default to undefined]
**is_custom_app** | **boolean** | True when the store was connected with the merchant\&#39;s own Shopify app (Client ID and secret) rather than the FlowHunt app. | [optional] [default to false]

## Example

```typescript
import { ShopifyIntegrationResponse } from 'flowhunt';

const instance: ShopifyIntegrationResponse = {
    shop_url,
    shopify_client_id,
    is_custom_app,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
