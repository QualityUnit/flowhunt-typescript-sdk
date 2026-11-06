# AmICitedDomainCreateRequest

Schema for creating an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**homepage_url** | **string** | Full homepage URL of the domain. | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDomainCreateRequest } from 'flowhunt';

const instance: AmICitedDomainCreateRequest = {
    homepage_url,
    brand_name,
    tags,
    alert_settings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
