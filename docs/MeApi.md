# MeApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**completeUserOnboarding**](#completeuseronboarding) | **PATCH** /v2/users/me/onboarding | Complete User Onboarding|
|[**getUserOnboarding**](#getuseronboarding) | **GET** /v2/users/me/onboarding | Get User Onboarding|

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

