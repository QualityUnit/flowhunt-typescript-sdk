# SERPApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**serpSearch**](#serpsearch) | **POST** /v2/serp/serp/search | Serp Search|
|[**serpVolumes**](#serpvolumes) | **POST** /v2/serp/serp/volumes | Serp Volumes|
|[**serpVolumesPingback**](#serpvolumespingback) | **GET** /v2/serp/serp/volumes/pingback/{token}/{id}/{tag} | Serp Volumes Pingback|

# **serpSearch**
> Array<TaskResponse> serpSearch(serpSearchRequests)


### Example

```typescript
import {
    SERPApi,
    Configuration,
    SerpSearchRequests
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new SERPApi(configuration);

let workspaceId: string; // (default to undefined)
let serpSearchRequests: SerpSearchRequests; //

const { status, data } = await apiInstance.serpSearch(
    workspaceId,
    serpSearchRequests
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **serpSearchRequests** | **SerpSearchRequests**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<TaskResponse>**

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

# **serpVolumes**
> TaskResponse serpVolumes(serpVolumeRequest)


### Example

```typescript
import {
    SERPApi,
    Configuration,
    SerpVolumeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new SERPApi(configuration);

let workspaceId: string; // (default to undefined)
let serpVolumeRequest: SerpVolumeRequest; //

const { status, data } = await apiInstance.serpVolumes(
    workspaceId,
    serpVolumeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **serpVolumeRequest** | **SerpVolumeRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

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

# **serpVolumesPingback**
> TaskResponse serpVolumesPingback()


### Example

```typescript
import {
    SERPApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new SERPApi(configuration);

let token: string; // (default to undefined)
let id: string; // (default to undefined)
let tag: string; // (default to undefined)

const { status, data } = await apiInstance.serpVolumesPingback(
    token,
    id,
    tag
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] |  | defaults to undefined|
| **id** | [**string**] |  | defaults to undefined|
| **tag** | [**string**] |  | defaults to undefined|


### Return type

**TaskResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

