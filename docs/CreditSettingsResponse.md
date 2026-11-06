# CreditSettingsResponse

The user\'s own auto-recharge and low-balance-alert settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**auto_recharge_enabled** | **boolean** | Whether auto-recharge is enabled for your account | [default to undefined]
**auto_recharge_threshold** | **number** |  | [optional] [default to undefined]
**auto_recharge_amount** | **number** |  | [optional] [default to undefined]
**credit_alert_threshold** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { CreditSettingsResponse } from 'flowhunt';

const instance: CreditSettingsResponse = {
    auto_recharge_enabled,
    auto_recharge_threshold,
    auto_recharge_amount,
    credit_alert_threshold,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
