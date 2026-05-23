# ProjectIssuesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addUserComment**](#addusercomment) | **POST** /v2/projects/{project_id}/issues/{issue_id}/comments | Add User Comment|
|[**cancelAllIssues**](#cancelallissues) | **POST** /v2/projects/{project_id}/issues/cancel-all | Cancel All Issues|
|[**cancelIssue**](#cancelissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/cancel | Cancel Issue|
|[**createProjectIssue**](#createprojectissue) | **POST** /v2/projects/{project_id}/issues/create | Create Project Issue|
|[**deleteIssue**](#deleteissue) | **DELETE** /v2/projects/{project_id}/issues/{issue_id} | Delete Issue|
|[**getProjectIssue**](#getprojectissue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue|
|[**searchProjectIssues**](#searchprojectissues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues|
|[**updateProjectIssue**](#updateprojectissue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue|

# **addUserComment**
> ProjectIssueResponse addUserComment(projectIssueCommentCreate)


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration,
    ProjectIssueCommentCreate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueCommentCreate: ProjectIssueCommentCreate; //

const { status, data } = await apiInstance.addUserComment(
    projectId,
    issueId,
    workspaceId,
    projectIssueCommentCreate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueCommentCreate** | **ProjectIssueCommentCreate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueResponse**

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

# **cancelAllIssues**
> Completed cancelAllIssues()


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelAllIssues(
    projectId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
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

# **cancelIssue**
> ProjectIssueResponse cancelIssue()


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelIssue(
    projectId,
    issueId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueResponse**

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

# **createProjectIssue**
> ProjectIssueResponse createProjectIssue(projectIssueCreate)


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration,
    ProjectIssueCreate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueCreate: ProjectIssueCreate; //

const { status, data } = await apiInstance.createProjectIssue(
    projectId,
    workspaceId,
    projectIssueCreate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueCreate** | **ProjectIssueCreate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueResponse**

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

# **deleteIssue**
> Completed deleteIssue()


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteIssue(
    projectId,
    issueId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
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

# **getProjectIssue**
> ProjectIssueResponse getProjectIssue()


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getProjectIssue(
    projectId,
    issueId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueResponse**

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

# **searchProjectIssues**
> ProjectIssueSearchResponse searchProjectIssues(projectIssueSearchRequest)


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration,
    ProjectIssueSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueSearchRequest: ProjectIssueSearchRequest; //

const { status, data } = await apiInstance.searchProjectIssues(
    projectId,
    workspaceId,
    projectIssueSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueSearchRequest** | **ProjectIssueSearchRequest**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueSearchResponse**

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

# **updateProjectIssue**
> ProjectIssueResponse updateProjectIssue(projectIssueUpdate)


### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration,
    ProjectIssueUpdate
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let issueId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectIssueUpdate: ProjectIssueUpdate; //

const { status, data } = await apiInstance.updateProjectIssue(
    projectId,
    issueId,
    workspaceId,
    projectIssueUpdate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectIssueUpdate** | **ProjectIssueUpdate**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueResponse**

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

