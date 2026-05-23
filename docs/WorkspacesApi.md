# WorkspacesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addWorkspaceUser**](#addworkspaceuser) | **POST** /v2/workspaces/{workspace_id}/add-member | Add Workspace User|
|[**createWorkspace**](#createworkspace) | **POST** /v2/workspaces/create | Create Workspace|
|[**deleteWorkspace**](#deleteworkspace) | **DELETE** /v2/workspaces/{workspace_id} | Delete Workspace|
|[**deleteWorkspaceUser**](#deleteworkspaceuser) | **DELETE** /v2/workspaces/{workspace_id}/{user_id} | Delete Workspace User|
|[**getWorkspace**](#getworkspace) | **POST** /v2/workspaces/{workspace_id} | Get Workspace|
|[**searchMyWorkspaces**](#searchmyworkspaces) | **POST** /v2/workspaces/me/my_workspaces | Search My Workspaces|
|[**searchWorkspaceUsers**](#searchworkspaceusers) | **POST** /v2/workspaces/{workspace_id}/users | Search Workspace Users|
|[**transferWorkspaceOwnership**](#transferworkspaceownership) | **POST** /v2/workspaces/{workspace_id}/transfer-ownership/{new_owner_user_id} | Transfer Workspace Ownership|
|[**updateWorkspace**](#updateworkspace) | **PUT** /v2/workspaces/{workspace_id} | Update Workspace|
|[**updateWorkspaceAutoRecharge**](#updateworkspaceautorecharge) | **PUT** /v2/workspaces/{workspace_id}/auto-recharge | Update Workspace Auto Recharge|
|[**updateWorkspaceCreditAlertThreshold**](#updateworkspacecreditalertthreshold) | **PUT** /v2/workspaces/{workspace_id}/credit-alert-threshold | Update Workspace Credit Alert Threshold|
|[**updateWorkspaceCreditLimit**](#updateworkspacecreditlimit) | **PUT** /v2/workspaces/{workspace_id}/credit-limit | Update Workspace Credit Limit|
|[**updateWorkspaceUser**](#updateworkspaceuser) | **PUT** /v2/workspaces/{workspace_id}/{user_id} | Update Workspace User|

# **addWorkspaceUser**
> Completed addWorkspaceUser(workspaceUserCreateRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceUserCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceUserCreateRequest: WorkspaceUserCreateRequest; //

const { status, data } = await apiInstance.addWorkspaceUser(
    workspaceId,
    workspaceUserCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceUserCreateRequest** | **WorkspaceUserCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **createWorkspace**
> WorkspaceResponse createWorkspace(workspaceCreateRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceCreateRequest: WorkspaceCreateRequest; //

const { status, data } = await apiInstance.createWorkspace(
    workspaceCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceCreateRequest** | **WorkspaceCreateRequest**|  | |


### Return type

**WorkspaceResponse**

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

# **deleteWorkspace**
> Completed deleteWorkspace()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteWorkspace(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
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

# **deleteWorkspaceUser**
> Completed deleteWorkspaceUser()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let userId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteWorkspaceUser(
    workspaceId,
    userId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **userId** | [**string**] |  | defaults to undefined|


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

# **getWorkspace**
> WorkspaceResponse getWorkspace()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWorkspace(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceResponse**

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

# **searchMyWorkspaces**
> Array<WorkspaceRole> searchMyWorkspaces(workspaceSearchRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceSearchRequest: WorkspaceSearchRequest; //

const { status, data } = await apiInstance.searchMyWorkspaces(
    workspaceSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceSearchRequest** | **WorkspaceSearchRequest**|  | |


### Return type

**Array<WorkspaceRole>**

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

# **searchWorkspaceUsers**
> Array<WorkspaceUserResponse> searchWorkspaceUsers(workspaceUsersSearchRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceUsersSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceUsersSearchRequest: WorkspaceUsersSearchRequest; //

const { status, data } = await apiInstance.searchWorkspaceUsers(
    workspaceId,
    workspaceUsersSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceUsersSearchRequest** | **WorkspaceUsersSearchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WorkspaceUserResponse>**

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

# **transferWorkspaceOwnership**
> Completed transferWorkspaceOwnership()

Transfer workspace ownership from current owner to another user. Only workspace owners and sudoers can perform this action. The old owner will become an Administrator.

### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let newOwnerUserId: string; // (default to undefined)

const { status, data } = await apiInstance.transferWorkspaceOwnership(
    workspaceId,
    newOwnerUserId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **newOwnerUserId** | [**string**] |  | defaults to undefined|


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

# **updateWorkspace**
> Completed updateWorkspace(workspaceUpdateRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceUpdateRequest: WorkspaceUpdateRequest; //

const { status, data } = await apiInstance.updateWorkspace(
    workspaceId,
    workspaceUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceUpdateRequest** | **WorkspaceUpdateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **updateWorkspaceAutoRecharge**
> WorkspaceResponse updateWorkspaceAutoRecharge(workspaceAutoRechargeRequest)

Update the auto-recharge settings for a workspace.  When enabled, the workspace is automatically topped up with ``amount`` credits whenever the available balance drops below ``threshold``. Requires a paid subscription plan with a payment method on file. Only workspace owners and admins can update this setting.

### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceAutoRechargeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceAutoRechargeRequest: WorkspaceAutoRechargeRequest; //

const { status, data } = await apiInstance.updateWorkspaceAutoRecharge(
    workspaceId,
    workspaceAutoRechargeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceAutoRechargeRequest** | **WorkspaceAutoRechargeRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceResponse**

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

# **updateWorkspaceCreditAlertThreshold**
> WorkspaceResponse updateWorkspaceCreditAlertThreshold(workspaceCreditAlertThresholdRequest)

Update the credit alert threshold for a workspace. When the credit balance drops to or below the threshold, email and in-app notifications are sent. Set credit_alert_threshold to null to use the system default (10% of monthly plan value). Available to all plan tiers. Only workspace owners and admins can update this setting.

### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceCreditAlertThresholdRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceCreditAlertThresholdRequest: WorkspaceCreditAlertThresholdRequest; //

const { status, data } = await apiInstance.updateWorkspaceCreditAlertThreshold(
    workspaceId,
    workspaceCreditAlertThresholdRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceCreditAlertThresholdRequest** | **WorkspaceCreditAlertThresholdRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceResponse**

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

# **updateWorkspaceCreditLimit**
> WorkspaceResponse updateWorkspaceCreditLimit(workspaceCreditLimitRequest)

Update the credit consumption limit for a workspace. Only available for workspace owners with AGENCY or ENTERPRISE subscription plans. Set credit_limit to null to remove the limit.

### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceCreditLimitRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let workspaceCreditLimitRequest: WorkspaceCreditLimitRequest; //

const { status, data } = await apiInstance.updateWorkspaceCreditLimit(
    workspaceId,
    workspaceCreditLimitRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceCreditLimitRequest** | **WorkspaceCreditLimitRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceResponse**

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

# **updateWorkspaceUser**
> Completed updateWorkspaceUser(workspaceUserUpdateRequest)


### Example

```typescript
import {
    WorkspacesApi,
    Configuration,
    WorkspaceUserUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let userId: string; // (default to undefined)
let workspaceUserUpdateRequest: WorkspaceUserUpdateRequest; //

const { status, data } = await apiInstance.updateWorkspaceUser(
    workspaceId,
    userId,
    workspaceUserUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceUserUpdateRequest** | **WorkspaceUserUpdateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|
| **userId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

