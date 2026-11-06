# AmICitedAdminFingerprintsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createFingerprint**](#createfingerprint) | **POST** /v2/amicited/admin/fingerprints | Create Fingerprint|
|[**deleteFingerprint**](#deletefingerprint) | **DELETE** /v2/amicited/admin/fingerprints/{fingerprint_id} | Delete Fingerprint|
|[**getHealthSummary**](#gethealthsummary) | **GET** /v2/amicited/admin/fingerprints/health | Get Health Summary|
|[**listFingerprints**](#listfingerprints) | **GET** /v2/amicited/admin/fingerprints | List Fingerprints|
|[**reactivateFingerprint**](#reactivatefingerprint) | **POST** /v2/amicited/admin/fingerprints/{fingerprint_id}/reactivate | Reactivate Fingerprint|

# **createFingerprint**
> AmICitedFingerprintResponse createFingerprint(amICitedFingerprintCreateRequest)

Manually add a new fingerprint.

### Example

```typescript
import {
    AmICitedAdminFingerprintsApi,
    Configuration,
    AmICitedFingerprintCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdminFingerprintsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedFingerprintCreateRequest: AmICitedFingerprintCreateRequest; //

const { status, data } = await apiInstance.createFingerprint(
    workspaceId,
    amICitedFingerprintCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedFingerprintCreateRequest** | **AmICitedFingerprintCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedFingerprintResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteFingerprint**
> deleteFingerprint()

Remove a fingerprint.

### Example

```typescript
import {
    AmICitedAdminFingerprintsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdminFingerprintsApi(configuration);

let fingerprintId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteFingerprint(
    fingerprintId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **fingerprintId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getHealthSummary**
> AmICitedFingerprintHealthSummaryResponse getHealthSummary()

Return summary dashboard stats for fingerprints.

### Example

```typescript
import {
    AmICitedAdminFingerprintsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdminFingerprintsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let provider: string; //Filter by provider (optional) (default to undefined)

const { status, data } = await apiInstance.getHealthSummary(
    workspaceId,
    provider
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **provider** | [**string**] | Filter by provider | (optional) defaults to undefined|


### Return type

**AmICitedFingerprintHealthSummaryResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **listFingerprints**
> AmICitedFingerprintListResponse listFingerprints()

List all fingerprints with their health metrics.

### Example

```typescript
import {
    AmICitedAdminFingerprintsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdminFingerprintsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let provider: string; //Filter by provider (optional) (default to undefined)

const { status, data } = await apiInstance.listFingerprints(
    workspaceId,
    provider
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **provider** | [**string**] | Filter by provider | (optional) defaults to undefined|


### Return type

**AmICitedFingerprintListResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **reactivateFingerprint**
> AmICitedFingerprintResponse reactivateFingerprint()

Manually reactivate an expired fingerprint.

### Example

```typescript
import {
    AmICitedAdminFingerprintsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAdminFingerprintsApi(configuration);

let fingerprintId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.reactivateFingerprint(
    fingerprintId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **fingerprintId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedFingerprintResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

