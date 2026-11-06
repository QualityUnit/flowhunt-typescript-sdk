# UptimeAlertChannelSchema

Redacted alert channel config returned to API clients.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**type** | **string** |  | [default to undefined]
**webhook_url** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**has_secret** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { UptimeAlertChannelSchema } from 'flowhunt';

const instance: UptimeAlertChannelSchema = {
    type,
    webhook_url,
    url,
    has_secret,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
