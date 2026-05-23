# ProjectIssueTagsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createProjectIssueTag**](#createprojectissuetag) | **POST** /v2/projects/{project_id}/tags/create | Create Project Issue Tag|
|[**deleteProjectIssueTag**](#deleteprojectissuetag) | **DELETE** /v2/projects/{project_id}/tags/{tag_id} | Delete Project Issue Tag|
|[**getProjectIssueTag**](#getprojectissuetag) | **GET** /v2/projects/{project_id}/tags/{tag_id} | Get Project Issue Tag|
|[**searchProjectIssueTags**](#searchprojectissuetags) | **POST** /v2/projects/{project_id}/tags/ | Search Project Issue Tags|
|[**updateProjectIssueTag**](#updateprojectissuetag) | **PUT** /v2/projects/{project_id}/tags/{tag_id} | Update Project Issue Tag|

# **createProjectIssueTag**
> ProjectIssueTagResponse createProjectIssueTag(projectIssueTagCreate)


### Example

```typescript
import {
    ProjectIssueTagsApi,
    Configuration,
    ProjectIssueTagCreate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssueTagsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueTagCreate: ProjectIssueTagCreate; //

const { status, data } = await apiInstance.createProjectIssueTag(
    projectId,
    workspaceId,
    projectIssueTagCreate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueTagCreate** | **ProjectIssueTagCreate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueTagResponse**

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

# **deleteProjectIssueTag**
> Completed deleteProjectIssueTag()


### Example

```typescript
import {
    ProjectIssueTagsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssueTagsApi(configuration);

let projectId: string; // (default to undefined)
let tagId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteProjectIssueTag(
    projectId,
    tagId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **tagId** | [**string**] |  | defaults to undefined|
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

# **getProjectIssueTag**
> ProjectIssueTagResponse getProjectIssueTag()


### Example

```typescript
import {
    ProjectIssueTagsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssueTagsApi(configuration);

let projectId: string; // (default to undefined)
let tagId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getProjectIssueTag(
    projectId,
    tagId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **tagId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueTagResponse**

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

# **searchProjectIssueTags**
> Array<ProjectIssueTagResponse> searchProjectIssueTags(projectIssueTagSearchRequest)


### Example

```typescript
import {
    ProjectIssueTagsApi,
    Configuration,
    ProjectIssueTagSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssueTagsApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueTagSearchRequest: ProjectIssueTagSearchRequest; //

const { status, data } = await apiInstance.searchProjectIssueTags(
    projectId,
    workspaceId,
    projectIssueTagSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueTagSearchRequest** | **ProjectIssueTagSearchRequest**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ProjectIssueTagResponse>**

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

# **updateProjectIssueTag**
> ProjectIssueTagResponse updateProjectIssueTag(projectIssueTagUpdate)


### Example

```typescript
import {
    ProjectIssueTagsApi,
    Configuration,
    ProjectIssueTagUpdate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssueTagsApi(configuration);

let projectId: string; // (default to undefined)
let tagId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueTagUpdate: ProjectIssueTagUpdate; //

const { status, data } = await apiInstance.updateProjectIssueTag(
    projectId,
    tagId,
    workspaceId,
    projectIssueTagUpdate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueTagUpdate** | **ProjectIssueTagUpdate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **tagId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueTagResponse**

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

