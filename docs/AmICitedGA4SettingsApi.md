# AmICitedGA4SettingsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createIdentitySpace**](#createidentityspace) | **POST** /v2/amicited/identity-spaces | Create Identity Space|
|[**deleteIdentitySpace**](#deleteidentityspace) | **DELETE** /v2/amicited/identity-spaces/{space_id} | Delete Identity Space|
|[**getGa4CleansingDiagnostics**](#getga4cleansingdiagnostics) | **GET** /v2/amicited/ga4-cleansing-rules/diagnostics | Get Ga4 Cleansing Diagnostics|
|[**getGa4CleansingRules**](#getga4cleansingrules) | **GET** /v2/amicited/ga4-cleansing-rules | Get Ga4 Cleansing Rules|
|[**getGa4Settings**](#getga4settings) | **GET** /v2/amicited/ga4-settings | Get Ga4 Settings|
|[**getIdentitySpace**](#getidentityspace) | **GET** /v2/amicited/identity-spaces/{space_id} | Get Identity Space|
|[**listIdentitySpaces**](#listidentityspaces) | **GET** /v2/amicited/identity-spaces | List Identity Spaces|
|[**replaceGa4CleansingRules**](#replacega4cleansingrules) | **PUT** /v2/amicited/ga4-cleansing-rules | Replace Ga4 Cleansing Rules|
|[**updateGa4Settings**](#updatega4settings) | **PUT** /v2/amicited/ga4-settings | Update Ga4 Settings|
|[**updateIdentitySpace**](#updateidentityspace) | **PATCH** /v2/amicited/identity-spaces/{space_id} | Update Identity Space|

# **createIdentitySpace**
> AmICitedIdentitySpaceResponse createIdentitySpace(amICitedIdentitySpaceUpsertRequest)

Create a credit- and plan-gated identity space.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration,
    AmICitedIdentitySpaceUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedIdentitySpaceUpsertRequest: AmICitedIdentitySpaceUpsertRequest; //

const { status, data } = await apiInstance.createIdentitySpace(
    workspaceId,
    amICitedIdentitySpaceUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedIdentitySpaceUpsertRequest** | **AmICitedIdentitySpaceUpsertRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIdentitySpaceResponse**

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

# **deleteIdentitySpace**
> AmICitedIdentitySpaceGenerationResponse deleteIdentitySpace()

Delete a space without a credit gate and return the effective generation.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let spaceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteIdentitySpace(
    spaceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **spaceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIdentitySpaceGenerationResponse**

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

# **getGa4CleansingDiagnostics**
> AmICitedGA4CleansingDiagnosticsResponse getGa4CleansingDiagnostics()

Return excluded and quarantined events grouped by cleaning reason.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain scope (default to undefined)

const { status, data } = await apiInstance.getGa4CleansingDiagnostics(
    startDate,
    endDate,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain scope | defaults to undefined|


### Return type

**AmICitedGA4CleansingDiagnosticsResponse**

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

# **getGa4CleansingRules**
> AmICitedGA4CleansingRulesResponse getGa4CleansingRules()

Return all seven categories and their current configuration generation.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain scope (default to undefined)

const { status, data } = await apiInstance.getGa4CleansingRules(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain scope | defaults to undefined|


### Return type

**AmICitedGA4CleansingRulesResponse**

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

# **getGa4Settings**
> AmICitedGA4SettingsResponse getGa4Settings()

Return retention, attribution lookback, privacy, and stored volume.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Exact domain scope (default to undefined)

const { status, data } = await apiInstance.getGa4Settings(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Exact domain scope | defaults to undefined|


### Return type

**AmICitedGA4SettingsResponse**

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

# **getIdentitySpace**
> AmICitedIdentitySpaceResponse getIdentitySpace()

Return one identity space within the requested workspace.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let spaceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getIdentitySpace(
    spaceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **spaceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIdentitySpaceResponse**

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

# **listIdentitySpaces**
> AmICitedIdentitySpaceListResponse listIdentitySpaces()

Return every declared identity space in the workspace.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listIdentitySpaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIdentitySpaceListResponse**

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

# **replaceGa4CleansingRules**
> AmICitedGA4CleansingRulesResponse replaceGa4CleansingRules(amICitedGA4CleansingRulesReplaceRequest)

Replace and publish the domain\'s complete ruleset in one save.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration,
    AmICitedGA4CleansingRulesReplaceRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain scope (default to undefined)
let amICitedGA4CleansingRulesReplaceRequest: AmICitedGA4CleansingRulesReplaceRequest; //

const { status, data } = await apiInstance.replaceGa4CleansingRules(
    workspaceId,
    domainId,
    amICitedGA4CleansingRulesReplaceRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedGA4CleansingRulesReplaceRequest** | **AmICitedGA4CleansingRulesReplaceRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain scope | defaults to undefined|


### Return type

**AmICitedGA4CleansingRulesResponse**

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

# **updateGa4Settings**
> AmICitedGA4SettingsResponse updateGa4Settings(amICitedGA4SettingsUpdateRequest)

Set GA4 retention and the domain\'s attribution lookback windows.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration,
    AmICitedGA4SettingsUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Exact domain scope (default to undefined)
let amICitedGA4SettingsUpdateRequest: AmICitedGA4SettingsUpdateRequest; //

const { status, data } = await apiInstance.updateGa4Settings(
    workspaceId,
    domainId,
    amICitedGA4SettingsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedGA4SettingsUpdateRequest** | **AmICitedGA4SettingsUpdateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Exact domain scope | defaults to undefined|


### Return type

**AmICitedGA4SettingsResponse**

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

# **updateIdentitySpace**
> AmICitedIdentitySpaceResponse updateIdentitySpace(amICitedIdentitySpaceUpsertRequest)

Replace one identity space after its update credit gate.

### Example

```typescript
import {
    AmICitedGA4SettingsApi,
    Configuration,
    AmICitedIdentitySpaceUpsertRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedGA4SettingsApi(configuration);

let spaceId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedIdentitySpaceUpsertRequest: AmICitedIdentitySpaceUpsertRequest; //

const { status, data } = await apiInstance.updateIdentitySpace(
    spaceId,
    workspaceId,
    amICitedIdentitySpaceUpsertRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedIdentitySpaceUpsertRequest** | **AmICitedIdentitySpaceUpsertRequest**|  | |
| **spaceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedIdentitySpaceResponse**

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

