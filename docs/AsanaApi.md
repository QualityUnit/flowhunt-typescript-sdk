# AsanaApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAsanaProjectTasks**](#getasanaprojecttasks) | **GET** /v2/integrations/asana/{integration_id}/projects/{project_gid}/tasks | Get Asana Project Tasks|
|[**getAsanaProjects**](#getasanaprojects) | **GET** /v2/integrations/asana/{integration_id}/projects | Get Asana Projects|
|[**getAsanaUsers**](#getasanausers) | **GET** /v2/integrations/asana/{integration_id}/users | Get Asana Users|
|[**getAsanaWorkspaces**](#getasanaworkspaces) | **GET** /v2/integrations/asana/ | Get Asana Workspaces|

# **getAsanaProjectTasks**
> Array<AsanaTaskResponse> getAsanaProjectTasks()


### Example

```typescript
import {
    AsanaApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AsanaApi(configuration);

let integrationId: string; // (default to undefined)
let projectGid: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaProjectTasks(
    integrationId,
    projectGid,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **projectGid** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaTaskResponse>**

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

# **getAsanaProjects**
> Array<AsanaProjectResponse> getAsanaProjects()


### Example

```typescript
import {
    AsanaApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AsanaApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaProjects(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaProjectResponse>**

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

# **getAsanaUsers**
> Array<AsanaUserResponse> getAsanaUsers()


### Example

```typescript
import {
    AsanaApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AsanaApi(configuration);

let integrationId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaUsers(
    integrationId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **integrationId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaUserResponse>**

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

# **getAsanaWorkspaces**
> Array<AsanaWorkspaceResponse> getAsanaWorkspaces()


### Example

```typescript
import {
    AsanaApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AsanaApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getAsanaWorkspaces(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<AsanaWorkspaceResponse>**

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

