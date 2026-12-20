# UserResponse


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** | User ID | [default to undefined]
**email** | **string** | Email of the user | [default to undefined]
**username** | **string** | Name of the user | [default to undefined]
**is_active** | **boolean** |  | [optional] [default to undefined]
**avatar_url** | **string** |  | [optional] [default to undefined]
**api_key_workspace_id** | **string** |  | [optional] [default to undefined]
**product_plans** | [**{ [key: string]: SubscriptionPlan; }**](SubscriptionPlan.md) |  | [optional] [default to undefined]
**billing_provider** | [**BillingProvider**](BillingProvider.md) |  | [optional] [default to undefined]
**billing_business_id** | **string** |  | [optional] [default to undefined]
**billing_tax_id** | **string** |  | [optional] [default to undefined]
**sudoer** | **boolean** | Whether the user has superuser privileges | [optional] [default to false]
**onboarding** | [**OnboardingStateResponse**](OnboardingStateResponse.md) |  | [optional] [default to undefined]
**account_just_created** | **boolean** | True on the FIRST /v2/auth/me response after account creation, false thereafter. The frontend uses this one-shot flag to fire the Trial_sign_up GTM dataLayer event exactly once per account across concurrent tabs, reloads and devices (issue #6983). Always false for internal email domains configured via TRIAL_SIGN_UP_INTERNAL_EMAIL_DOMAINS. | [optional] [default to false]
**white_label_end_user** | **boolean** | True when the user has no workspace of their own and only belongs to white label workspaces as a maintainer or guest. They cannot create workspaces; the frontend hides the create-workspace controls. | [optional] [default to false]
**affiliate_referral_eligible** | **boolean** |  | [optional] [default to undefined]

## Example

```typescript
import { UserResponse } from 'flowhunt';

const instance: UserResponse = {
    user_id,
    email,
    username,
    is_active,
    avatar_url,
    api_key_workspace_id,
    product_plans,
    billing_provider,
    billing_business_id,
    billing_tax_id,
    sudoer,
    onboarding,
    account_just_created,
    white_label_end_user,
    affiliate_referral_eligible,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
