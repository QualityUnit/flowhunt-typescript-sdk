# AmICitedDomainsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**activateAmicitedDomain**](#activateamiciteddomain) | **POST** /v2/amicited/domains/{domain_id}/activate | Activate Amicited Domain|
|[**createAmicitedDomain**](#createamiciteddomain) | **POST** /v2/amicited/domains | Create Amicited Domain|
|[**deleteAmicitedDomain**](#deleteamiciteddomain) | **DELETE** /v2/amicited/domains/{domain_id} | Delete Amicited Domain|
|[**getActiveAmicitedDomain**](#getactiveamiciteddomain) | **GET** /v2/amicited/domains/active | Get Active Amicited Domain|
|[**getAmicitedDomain**](#getamiciteddomain) | **GET** /v2/amicited/domains/{domain_id} | Get Amicited Domain|
|[**listAmicitedDomains**](#listamiciteddomains) | **GET** /v2/amicited/domains | List Amicited Domains|
|[**reactivateAmicitedDomain**](#reactivateamiciteddomain) | **POST** /v2/amicited/domains/{domain_id}/reactivate | Reactivate Amicited Domain|
|[**updateAmicitedDomain**](#updateamiciteddomain) | **PUT** /v2/amicited/domains/{domain_id} | Update Amicited Domain|

# **activateAmicitedDomain**
> AmICitedDomainResponse activateAmicitedDomain()

Activate this domain and deactivate every other in the workspace.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.activateAmicitedDomain(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

# **createAmicitedDomain**
> AmICitedDomainResponse createAmicitedDomain(amICitedDomainCreateRequest)

Create a new AmICited domain.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration,
    AmICitedDomainCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedDomainCreateRequest: AmICitedDomainCreateRequest; //

const { status, data } = await apiInstance.createAmicitedDomain(
    workspaceId,
    amICitedDomainCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedDomainCreateRequest** | **AmICitedDomainCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

# **deleteAmicitedDomain**
> Completed deleteAmicitedDomain()

Delete an AmICited domain.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedDomain(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **getActiveAmicitedDomain**
> AmICitedDomainResponse getActiveAmicitedDomain()

Fetch the currently-active domain in the workspace.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getActiveAmicitedDomain(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

# **getAmicitedDomain**
> AmICitedDomainResponse getAmicitedDomain()

Fetch a single AmICited domain by its ID.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedDomain(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

# **listAmicitedDomains**
> Array<AmICitedDomainResponse> listAmicitedDomains()

List every AmICited domain in the workspace.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedDomains(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AmICitedDomainResponse>**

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

# **reactivateAmicitedDomain**
> AmICitedDomainResponse reactivateAmicitedDomain()

Clear this domain\'s credit block after revalidating billing.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.reactivateAmicitedDomain(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

# **updateAmicitedDomain**
> AmICitedDomainResponse updateAmicitedDomain(amICitedDomainUpdateRequest)

Update an AmICited domain.

### Example

```typescript
import {
    AmICitedDomainsApi,
    Configuration,
    AmICitedDomainUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedDomainsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedDomainUpdateRequest: AmICitedDomainUpdateRequest; //

const { status, data } = await apiInstance.updateAmicitedDomain(
    domainId,
    workspaceId,
    amICitedDomainUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedDomainUpdateRequest** | **AmICitedDomainUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedDomainResponse**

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

