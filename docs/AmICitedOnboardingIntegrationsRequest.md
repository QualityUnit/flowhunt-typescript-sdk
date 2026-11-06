# AmICitedOnboardingIntegrationsRequest

Body for PATCH /v2/users/me/onboarding/amicited-integrations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**integrations** | [**Array&lt;AmICitedOnboardingIntegration&gt;**](AmICitedOnboardingIntegration.md) | Data sources the user ticked on the AmICited wizard\&#39;s last step. An empty list is valid — the step is optional. Each source may appear at most once. | [optional] [default to undefined]

## Example

```typescript
import { AmICitedOnboardingIntegrationsRequest } from 'flowhunt';

const instance: AmICitedOnboardingIntegrationsRequest = {
    integrations,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
