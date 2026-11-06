# MeApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**completeUserOnboarding**](#completeuseronboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding|
|[**getUserOnboarding**](#getuseronboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding|
|[**recordAffiliateReferral**](#recordaffiliatereferral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral|
|[**saveAistudioOnboardingSetup**](#saveaistudioonboardingsetup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup|
|[**saveAmicitedOnboardingIntegrations**](#saveamicitedonboardingintegrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations|

# **completeUserOnboarding**
> OnboardingStateResponse completeUserOnboarding(completeOnboardingRequest)

Mark onboarding complete with the user\'s selected primary goal.

### Example

```typescript
import {
    MeApi,
    Configuration,
    CompleteOnboardingRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let completeOnboardingRequest: CompleteOnboardingRequest; //

const { status, data } = await apiInstance.completeUserOnboarding(
    completeOnboardingRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **completeOnboardingRequest** | **CompleteOnboardingRequest**|  | |


### Return type

**OnboardingStateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getUserOnboarding**
> OnboardingStateResponse getUserOnboarding()

Return the current user\'s onboarding state.

### Example

```typescript
import {
    MeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

const { status, data } = await apiInstance.getUserOnboarding();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**OnboardingStateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **recordAffiliateReferral**
> recordAffiliateReferral(affiliateReferralRequest)

Record the affiliate that referred the caller.  Posted once by the frontend when `/auth/me` first reports `account_just_created`, carrying what the browser held when the visitor arrived from an affiliate link.  Self-scoped, write-once, and time-boxed — all three enforced on the server, not inferred from the frontend calling it at the right moment. The caller can only attribute their own account; only while it has no referral yet; and only within minutes of the `/auth/me` response that claimed the account\'s one-shot `account_just_created` flag. Without that last check any credential for any unattributed account could attach an affiliate to years of existing revenue.  Returns 204 for an absent, existing, or expired referral. An expected-user mismatch returns 409 so a browser with a changed session retains the pending referral for its intended account rather than clearing it.

### Example

```typescript
import {
    MeApi,
    Configuration,
    AffiliateReferralRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let affiliateReferralRequest: AffiliateReferralRequest; //

const { status, data } = await apiInstance.recordAffiliateReferral(
    affiliateReferralRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **affiliateReferralRequest** | **AffiliateReferralRequest**|  | |


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **saveAistudioOnboardingSetup**
> OnboardingStateResponse saveAistudioOnboardingSetup(aIStudioOnboardingSetupRequest)

Record the AI Studio wizard\'s answers and mark that wizard finished.

### Example

```typescript
import {
    MeApi,
    Configuration,
    AIStudioOnboardingSetupRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let aIStudioOnboardingSetupRequest: AIStudioOnboardingSetupRequest; //

const { status, data } = await apiInstance.saveAistudioOnboardingSetup(
    aIStudioOnboardingSetupRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **aIStudioOnboardingSetupRequest** | **AIStudioOnboardingSetupRequest**|  | |


### Return type

**OnboardingStateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **saveAmicitedOnboardingIntegrations**
> OnboardingStateResponse saveAmicitedOnboardingIntegrations(amICitedOnboardingIntegrationsRequest)

Record the integrations the user picked on the AmICited wizard.

### Example

```typescript
import {
    MeApi,
    Configuration,
    AmICitedOnboardingIntegrationsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let amICitedOnboardingIntegrationsRequest: AmICitedOnboardingIntegrationsRequest; //

const { status, data } = await apiInstance.saveAmicitedOnboardingIntegrations(
    amICitedOnboardingIntegrationsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedOnboardingIntegrationsRequest** | **AmICitedOnboardingIntegrationsRequest**|  | |


### Return type

**OnboardingStateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

