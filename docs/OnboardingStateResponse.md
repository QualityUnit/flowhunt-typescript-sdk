# OnboardingStateResponse

Current onboarding state for the authenticated user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed** | **boolean** | Whether the user finished the welcome screen. | [default to undefined]
**primary_goal** | [**OnboardingPrimaryGoal**](OnboardingPrimaryGoal.md) |  | [optional] [default to undefined]
**completed_at** | **string** |  | [optional] [default to undefined]
**amicited_integrations** | [**Array&lt;AmICitedOnboardingIntegration&gt;**](AmICitedOnboardingIntegration.md) | Integrations the user asked for in the AmICited wizard. | [optional] [default to undefined]
**aistudio_integrations** | [**Array&lt;AIStudioOnboardingIntegration&gt;**](AIStudioOnboardingIntegration.md) | Systems the user asked their chatbot to reach in the AI Studio wizard. | [optional] [default to undefined]
**aistudio_completed** | **boolean** | Whether the user finished the AI Studio chatbot wizard. | [optional] [default to false]
**phone_number** | **string** |  | [optional] [default to undefined]
**acquisition_channel** | [**AcquisitionChannel**](AcquisitionChannel.md) |  | [optional] [default to undefined]
**acquisition_channel_other** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { OnboardingStateResponse } from 'flowhunt';

const instance: OnboardingStateResponse = {
    completed,
    primary_goal,
    completed_at,
    amicited_integrations,
    aistudio_integrations,
    aistudio_completed,
    phone_number,
    acquisition_channel,
    acquisition_channel_other,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
