# CompleteOnboardingRequest

Body for PATCH /v2/users/me/onboarding.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**primary_goal** | [**OnboardingPrimaryGoal**](OnboardingPrimaryGoal.md) | Product the user picked on the welcome screen. | [default to undefined]

## Example

```typescript
import { CompleteOnboardingRequest } from 'flowhunt';

const instance: CompleteOnboardingRequest = {
    primary_goal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
