# WorkspacesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**acceptInvitation**](#acceptinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/accept | Accept Invitation|
|[**addWorkspaceUser**](#addworkspaceuser) | **POST** /v2/workspaces/{workspace_id}/add-member | Add Workspace User|
|[**cancelWorkspaceInvitation**](#cancelworkspaceinvitation) | **DELETE** /v2/workspaces/{workspace_id}/invitations/{invitation_id} | Cancel Workspace Invitation|
|[**createWorkspace**](#createworkspace) | **POST** /v2/workspaces/create | Create Workspace|
|[**declineInvitation**](#declineinvitation) | **POST** /v2/workspaces/me/invitations/{invitation_id}/decline | Decline Invitation|
|[**deleteWorkspace**](#deleteworkspace) | **DELETE** /v2/workspaces/{workspace_id} | Delete Workspace|
|[**deleteWorkspaceUser**](#deleteworkspaceuser) | **DELETE** /v2/workspaces/{workspace_id}/{user_id} | Delete Workspace User|
|[**getMyInvitations**](#getmyinvitations) | **GET** /v2/workspaces/me/invitations | Get My Invitations|
|[**getWorkspace**](#getworkspace) | **POST** /v2/workspaces/{workspace_id} | Get Workspace|
|[**getWorkspaceInvitations**](#getworkspaceinvitations) | **GET** /v2/workspaces/{workspace_id}/invitations | Get Workspace Invitations|
|[**searchMyWorkspaces**](#searchmyworkspaces) | **POST** /v2/workspaces/me/my_workspaces | Search My Workspaces|
|[**searchWorkspaceUsers**](#searchworkspaceusers) | **POST** /v2/workspaces/{workspace_id}/users | Search Workspace Users|
|[**transferWorkspaceOwnership**](#transferworkspaceownership) | **POST** /v2/workspaces/{workspace_id}/transfer-ownership/{new_owner_user_id} | Transfer Workspace Ownership|
|[**updateWorkspace**](#updateworkspace) | **PUT** /v2/workspaces/{workspace_id} | Update Workspace|
|[**updateWorkspaceCreditAlertThreshold**](#updateworkspacecreditalertthreshold) | **PUT** /v2/workspaces/{workspace_id}/credit-alert-threshold | Update Workspace Credit Alert Threshold|
|[**updateWorkspaceCreditLimit**](#updateworkspacecreditlimit) | **PUT** /v2/workspaces/{workspace_id}/credit-limit | Update Workspace Credit Limit|
|[**updateWorkspaceUser**](#updateworkspaceuser) | **PUT** /v2/workspaces/{workspace_id}/{user_id} | Update Workspace User|

# **acceptInvitation**
> WorkspaceInvitationAcceptResponse acceptInvitation()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let invitationId: string; // (default to undefined)

const { status, data } = await apiInstance.acceptInvitation(
    invitationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invitationId** | [**string**] |  | defaults to undefined|


### Return type

**WorkspaceInvitationAcceptResponse**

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

# **cancelWorkspaceInvitation**
> Completed cancelWorkspaceInvitation()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)
let invitationId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelWorkspaceInvitation(
    workspaceId,
    invitationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **invitationId** | [**string**] |  | defaults to undefined|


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

# **declineInvitation**
> Completed declineInvitation()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let invitationId: string; // (default to undefined)

const { status, data } = await apiInstance.declineInvitation(
    invitationId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **invitationId** | [**string**] |  | defaults to undefined|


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

# **getMyInvitations**
> Array<WorkspaceInvitationResponse> getMyInvitations()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

const { status, data } = await apiInstance.getMyInvitations();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**Array<WorkspaceInvitationResponse>**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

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

# **getWorkspaceInvitations**
> Array<WorkspaceInvitationResponse> getWorkspaceInvitations()


### Example

```typescript
import {
    WorkspacesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WorkspacesApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getWorkspaceInvitations(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<WorkspaceInvitationResponse>**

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

Ask a workspace member to take over ownership of the workspace. Only workspace owners and sudoers can perform this action. Nothing changes until the member accepts the request; the old owner then becomes an Administrator.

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

# **updateWorkspaceCreditAlertThreshold**
> WorkspaceResponse updateWorkspaceCreditAlertThreshold(workspaceCreditAlertThresholdRequest)

Update the workspace-budget credit alert threshold. Used when the workspace has a credit limit: when the remaining workspace budget drops to or below the threshold, the low-credit email is sent, and the dashboard shows a banner when the threshold is above zero. Set credit_alert_threshold to null to turn the budget alert off, so the owner\'s own account alert applies. Only workspace owners and admins can update this setting. For the account-balance alert use PUT /v2/credits/alert.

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

