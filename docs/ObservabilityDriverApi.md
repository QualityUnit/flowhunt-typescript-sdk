# ObservabilityDriverApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**activateLangfuseObservabilityDriver**](#activatelangfuseobservabilitydriver) | **POST** /v2/observability_driver/langfuse | Activate Langfuse Observability Driver|
|[**deleteObservabilityDriver**](#deleteobservabilitydriver) | **DELETE** /v2/observability_driver/{driver_type} | Delete Observability Driver|
|[**getObservabilityDriver**](#getobservabilitydriver) | **GET** /v2/observability_driver/{driver_type} | Get Observability Driver|
|[**getObservabilityDriverWorkspace**](#getobservabilitydriverworkspace) | **POST** /v2/observability_driver/ | Get Observability Driver Workspace|
|[**updateLangfuseObservabilityDriver**](#updatelangfuseobservabilitydriver) | **PUT** /v2/observability_driver/langfuse | Update Langfuse Observability Driver|

# **activateLangfuseObservabilityDriver**
> ObservabilityDriverResponse activateLangfuseObservabilityDriver(langfuseRequest)


### Example

```typescript
import {
    ObservabilityDriverApi,
    Configuration,
    LangfuseRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ObservabilityDriverApi(configuration);

let workspaceId: string; // (default to undefined)
let langfuseRequest: LangfuseRequest; //

const { status, data } = await apiInstance.activateLangfuseObservabilityDriver(
    workspaceId,
    langfuseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **langfuseRequest** | **LangfuseRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ObservabilityDriverResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteObservabilityDriver**
> DriverSuccessResponse deleteObservabilityDriver()


### Example

```typescript
import {
    ObservabilityDriverApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ObservabilityDriverApi(configuration);

let driverType: DriverType; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteObservabilityDriver(
    driverType,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **driverType** | **DriverType** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**DriverSuccessResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getObservabilityDriver**
> ObservabilityDriverResponse getObservabilityDriver()


### Example

```typescript
import {
    ObservabilityDriverApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ObservabilityDriverApi(configuration);

let driverType: DriverType; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getObservabilityDriver(
    driverType,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **driverType** | **DriverType** |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ObservabilityDriverResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getObservabilityDriverWorkspace**
> Array<ObservabilityDriverResponse> getObservabilityDriverWorkspace()


### Example

```typescript
import {
    ObservabilityDriverApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ObservabilityDriverApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getObservabilityDriverWorkspace(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ObservabilityDriverResponse>**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateLangfuseObservabilityDriver**
> ObservabilityDriverResponse updateLangfuseObservabilityDriver(langfuseRequest)


### Example

```typescript
import {
    ObservabilityDriverApi,
    Configuration,
    LangfuseRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ObservabilityDriverApi(configuration);

let workspaceId: string; // (default to undefined)
let langfuseRequest: LangfuseRequest; //

const { status, data } = await apiInstance.updateLangfuseObservabilityDriver(
    workspaceId,
    langfuseRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **langfuseRequest** | **LangfuseRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ObservabilityDriverResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

