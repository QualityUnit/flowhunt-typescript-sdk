# ProjectIssuesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addUserComment**](#addusercomment) | **POST** /v2/projects/{project_id}/issues/{issue_id}/comments | Add User Comment|
|[**cancelAllIssues**](#cancelallissues) | **POST** /v2/projects/{project_id}/issues/cancel-all | Cancel All Issues|
|[**cancelIssue**](#cancelissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/cancel | Cancel Issue|
|[**createProjectIssue**](#createprojectissue) | **POST** /v2/projects/{project_id}/issues/create | Create Project Issue|
|[**deleteIssue**](#deleteissue) | **DELETE** /v2/projects/{project_id}/issues/{issue_id} | Delete Issue|
|[**deleteIssuesByStatus**](#deleteissuesbystatus) | **DELETE** /v2/projects/{project_id}/issues/by-status/{status} | Delete Issues By Status|
|[**dispatchIssue**](#dispatchissue) | **POST** /v2/projects/{project_id}/issues/{issue_id}/dispatch | Dispatch Issue|
|[**getProjectIssue**](#getprojectissue) | **GET** /v2/projects/{project_id}/issues/{issue_id} | Get Project Issue|
|[**reopenIssuesByStatus**](#reopenissuesbystatus) | **POST** /v2/projects/{project_id}/issues/by-status/{status}/reopen | Reopen Issues By Status|
|[**searchProjectIssues**](#searchprojectissues) | **POST** /v2/projects/{project_id}/issues/ | Search Project Issues|
|[**updateProjectIssue**](#updateprojectissue) | **PUT** /v2/projects/{project_id}/issues/{issue_id} | Update Project Issue|
|[**uploadArtefact**](#uploadartefact) | **POST** /v2/projects/{project_id}/issues/{issue_id}/artefacts | Upload Artefact|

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

# **deleteIssuesByStatus**
> ProjectIssueBulkDeleteResponse deleteIssuesByStatus()

Delete every issue with the given status in a project (kanban per-column \"delete all\"). Two-segment path so it never collides with the single-issue ``DELETE /{issue_id}`` route. The service rejects an unknown ``status`` with a 400 and stops in-flight work for the ``in_progress`` column before deleting.

### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let status: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteIssuesByStatus(
    projectId,
    status,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **status** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueBulkDeleteResponse**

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

# **dispatchIssue**
> Completed dispatchIssue()

Trigger dispatch for an issue created with ``defer_dispatch=true``.  The client calls this after its attachment uploads settle, so the agent\'s prompt includes the attachments instead of racing them. Idempotent — safe even if the 60s beat already dispatched the issue.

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

const { status, data } = await apiInstance.dispatchIssue(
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

# **reopenIssuesByStatus**
> ProjectIssueBulkReopenResponse reopenIssuesByStatus()

Reopen every issue with the given status in a project (kanban per-column \"reopen all\" on Done / Failed / Human Input Needed). Flips status→open and clears next_run so the periodic dispatcher picks the batch up immediately. The service rejects a status outside {done, failed, human_input_needed} with a 400.

### Example

```typescript
import {
    ProjectIssuesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectIssuesApi(configuration);

let projectId: string; // (default to undefined)
let status: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.reopenIssuesByStatus(
    projectId,
    status,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **status** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectIssueBulkReopenResponse**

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

# **uploadArtefact**
> ProjectIssueCommentArtefactResponse uploadArtefact()

Attach a file to an issue.  Multipart fields: - ``file``: the file bytes (+ filename + content_type from the   multipart envelope). - ``caption`` (optional): text shown above the artefact card.  Returns the created artefact\'s metadata so the caller can render the attached file without re-fetching the issue.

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
let file: string; //The file to attach (default to undefined)
let caption: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.uploadArtefact(
    projectId,
    issueId,
    workspaceId,
    file,
    caption
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **issueId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **file** | [**string**] | The file to attach | defaults to undefined|
| **caption** | [**string**] |  | (optional) defaults to undefined|


### Return type

**ProjectIssueCommentArtefactResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

