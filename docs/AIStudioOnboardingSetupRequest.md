# AIStudioOnboardingSetupRequest

Body for PATCH /v2/users/me/onboarding/aistudio-setup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integrations** | [**Array&lt;AIStudioOnboardingIntegration&gt;**](AIStudioOnboardingIntegration.md) | Systems the user asked their chatbot to reach, ticked on the AI Studio wizard\&#39;s tech-stack step. An empty list is valid — the step is optional. Each system may appear at most once. | [optional] [default to undefined]

## Example

```typescript
import { AIStudioOnboardingSetupRequest } from 'flowhunt';

const instance: AIStudioOnboardingSetupRequest = {
    integrations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
