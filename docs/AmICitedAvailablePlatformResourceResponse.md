# AmICitedAvailablePlatformResourceResponse

One selectable resource returned by a live platform client.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**integration_id** | **string** |  | [default to undefined]
**external_account_id** | **string** |  | [optional] [default to undefined]
**external_property** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to undefined]
**group** | **string** |  | [optional] [default to undefined]
**spend_micros_30d** | **number** |  | [optional] [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**export_available** | **boolean** |  | [optional] [default to undefined]
**export_error** | **string** |  | [optional] [default to undefined]
**hosting_available** | **boolean** |  | [optional] [default to undefined]
**hosting_service_account** | **string** |  | [optional] [default to undefined]
**ga4_account_id** | **string** |  | [optional] [default to undefined]
**connected_domains** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAvailablePlatformResourceResponse } from 'flowhunt';

const instance: AmICitedAvailablePlatformResourceResponse = {
    id,
    name,
    integration_id,
    external_account_id,
    external_property,
    status,
    group,
    spend_micros_30d,
    currency_code,
    export_available,
    export_error,
    hosting_available,
    hosting_service_account,
    ga4_account_id,
    connected_domains,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
