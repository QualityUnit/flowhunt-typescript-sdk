# MeApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**completeUserOnboarding**](#completeuseronboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding|
|[**getUserOnboarding**](#getuseronboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding|
|[**recordAffiliateReferral**](#recordaffiliatereferral) | **POST** /v2/users/me/signup-source | Record Affiliate Referral|
|[**reportClientError**](#reportclienterror) | **POST** /v2/users/me/client-errors | Report Client Error|
|[**saveAistudioOnboardingSetup**](#saveaistudioonboardingsetup) | **PATCH** /v2/users/me/onboarding/aistudio-setup | Save Aistudio Onboarding Setup|
|[**saveAmicitedOnboardingIntegrations**](#saveamicitedonboardingintegrations) | **PATCH** /v2/users/me/onboarding/amicited-integrations | Save Amicited Onboarding Integrations|
|[**saveOnboardingProfile**](#saveonboardingprofile) | **PATCH** /v2/users/me/onboarding/profile | Save Onboarding Profile|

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

Record the caller\'s signup source and any affiliate referral.  The first report within the signup window claims the source, even if it is empty. An expected-user mismatch returns 409 without recording either.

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

# **reportClientError**
> reportClientError(clientErrorReport)

Record a frontend crash for diagnosis; nothing is stored.

### Example

```typescript
import {
    MeApi,
    Configuration,
    ClientErrorReport
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let clientErrorReport: ClientErrorReport; //

const { status, data } = await apiInstance.reportClientError(
    clientErrorReport
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **clientErrorReport** | **ClientErrorReport**|  | |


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

# **saveOnboardingProfile**
> OnboardingStateResponse saveOnboardingProfile(onboardingProfileRequest)

Record the optional phone number and \"how did you find us\" answer.

### Example

```typescript
import {
    MeApi,
    Configuration,
    OnboardingProfileRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new MeApi(configuration);

let onboardingProfileRequest: OnboardingProfileRequest; //

const { status, data } = await apiInstance.saveOnboardingProfile(
    onboardingProfileRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **onboardingProfileRequest** | **OnboardingProfileRequest**|  | |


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

