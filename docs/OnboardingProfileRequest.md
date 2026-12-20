# OnboardingProfileRequest

Body for PATCH /v2/users/me/onboarding/profile.  Both fields are optional and replace the stored values: omitting one (or sending null) clears it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**phone_number** | **string** |  | [optional] [default to undefined]
**acquisition_channel** | [**AcquisitionChannel**](AcquisitionChannel.md) |  | [optional] [default to undefined]
**acquisition_channel_other** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { OnboardingProfileRequest } from 'flowhunt';

const instance: OnboardingProfileRequest = {
    phone_number,
    acquisition_channel,
    acquisition_channel_other,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
