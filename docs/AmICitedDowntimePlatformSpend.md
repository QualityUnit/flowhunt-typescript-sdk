# AmICitedDowntimePlatformSpend

Estimated spend one ad platform ran while the site was down.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ad_platform** | **string** |  | [default to undefined]
**spend_micros** | **number** | Estimate of spend that ran while the site was down, in the report currency; not a measured loss. | [default to undefined]
**method** | **string** | hourly prices each down hour from hourly spend rows; daily_share prorates the day\&#39;s spend by down minutes; mixed uses both. | [default to undefined]

## Example

```typescript
import { AmICitedDowntimePlatformSpend } from 'flowhunt';

const instance: AmICitedDowntimePlatformSpend = {
    ad_platform,
    spend_micros,
    method,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
