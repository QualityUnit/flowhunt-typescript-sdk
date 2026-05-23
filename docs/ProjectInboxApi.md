# ProjectInboxApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**archive**](#archive) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/archive | Archive|
|[**deleteEntry**](#deleteentry) | **DELETE** /v2/projects/{project_id}/inbox/{entry_id} | Delete Entry|
|[**getEntry**](#getentry) | **GET** /v2/projects/{project_id}/inbox/{entry_id} | Get Entry|
|[**markAllRead**](#markallread) | **POST** /v2/projects/{project_id}/inbox/mark-all-read | Mark All Read|
|[**markRead**](#markread) | **POST** /v2/projects/{project_id}/inbox/{entry_id}/read | Mark Read|
|[**searchProjectInbox**](#searchprojectinbox) | **POST** /v2/projects/{project_id}/inbox/ | Search Project Inbox|
|[**unreadCount**](#unreadcount) | **GET** /v2/projects/{project_id}/inbox/unread-count | Unread Count|

# **archive**
> ProjectInboxEntryResponse archive()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let entryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.archive(
    projectId,
    entryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **entryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectInboxEntryResponse**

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

# **deleteEntry**
> Completed deleteEntry()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let entryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteEntry(
    projectId,
    entryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **entryId** | [**string**] |  | defaults to undefined|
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

# **getEntry**
> ProjectInboxEntryResponse getEntry()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let entryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getEntry(
    projectId,
    entryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **entryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectInboxEntryResponse**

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

# **markAllRead**
> Completed markAllRead()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.markAllRead(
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

# **markRead**
> ProjectInboxEntryResponse markRead()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let entryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.markRead(
    projectId,
    entryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectId** | [**string**] |  | defaults to undefined|
| **entryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectInboxEntryResponse**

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

# **searchProjectInbox**
> ProjectInboxSearchResponse searchProjectInbox(projectInboxSearchRequest)


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration,
    ProjectInboxSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let projectInboxSearchRequest: ProjectInboxSearchRequest; //

const { status, data } = await apiInstance.searchProjectInbox(
    projectId,
    workspaceId,
    projectInboxSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **projectInboxSearchRequest** | **ProjectInboxSearchRequest**|  | |
| **projectId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ProjectInboxSearchResponse**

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

# **unreadCount**
> ProjectInboxUnreadCountResponse unreadCount()


### Example

```typescript
import {
    ProjectInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ProjectInboxApi(configuration);

let projectId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.unreadCount(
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

**ProjectInboxUnreadCountResponse**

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

