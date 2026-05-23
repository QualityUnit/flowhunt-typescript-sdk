# OnboardingStateResponse

Current onboarding state for the authenticated user.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**completed** | **boolean** | Whether the user finished the welcome screen. | [default to undefined]
**primary_goal** | [**OnboardingPrimaryGoal**](OnboardingPrimaryGoal.md) |  | [optional] [default to undefined]
**completed_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { OnboardingStateResponse } from 'flowhunt';

const instance: OnboardingStateResponse = {
    completed,
    primary_goal,
    completed_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
