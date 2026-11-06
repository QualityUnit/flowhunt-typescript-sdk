# AmICitedSpendReconciliation

Platform-reported spend compared with spend used by the report marts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **string** |  | [default to undefined]
**is_connected** | **boolean** |  | [default to undefined]
**platform_reported_spend_micros** | **number** |  | [default to undefined]
**report_spend_micros** | **number** |  | [default to undefined]
**difference_micros** | **number** |  | [default to undefined]
**reconciles** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedSpendReconciliation } from 'flowhunt';

const instance: AmICitedSpendReconciliation = {
    ad_platform,
    is_connected,
    platform_reported_spend_micros,
    report_spend_micros,
    difference_micros,
    reconciles,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
