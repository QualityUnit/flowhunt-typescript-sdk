# AmICitedInboxApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getUnreadCount**](#getunreadcount) | **GET** /v2/amicited/inbox/unread-count | Get Unread Count|
|[**getWorkspaceUnreadCount**](#getworkspaceunreadcount) | **GET** /v2/amicited/inbox/workspace/unread-count | Get Workspace Unread Count|
|[**listInboxEntries**](#listinboxentries) | **GET** /v2/amicited/inbox | List Inbox Entries|
|[**listWorkspaceInboxEntries**](#listworkspaceinboxentries) | **GET** /v2/amicited/inbox/workspace | List Workspace Inbox Entries|
|[**markAmicitedInboxAllRead**](#markamicitedinboxallread) | **POST** /v2/amicited/inbox/read-all | Mark Amicited Inbox All Read|
|[**markAmicitedInboxEntryRead**](#markamicitedinboxentryread) | **POST** /v2/amicited/inbox/{entry_id}/read | Mark Amicited Inbox Entry Read|
|[**markKindsRead**](#markkindsread) | **POST** /v2/amicited/inbox/read-kinds | Mark Kinds Read|
|[**markWorkspaceAllRead**](#markworkspaceallread) | **POST** /v2/amicited/inbox/workspace/read-all | Mark Workspace All Read|

# **getUnreadCount**
> AmICitedInboxUnreadCountResponse getUnreadCount()

Return the unread notification count for one AmICited domain.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.getUnreadCount(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedInboxUnreadCountResponse**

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

# **getWorkspaceUnreadCount**
> AmICitedInboxUnreadCountResponse getWorkspaceUnreadCount()

Return the unread notification count for an AmICited workspace.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getWorkspaceUnreadCount(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedInboxUnreadCountResponse**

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

# **listInboxEntries**
> AmICitedInboxListResponse listInboxEntries()

Return a filterable, paginated persistent notification feed.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let status: InboxStatus; //Notification status (optional) (default to undefined)
let page: number; //One-indexed page (optional) (default to 1)
let pageSize: number; //Entries per page (optional) (default to 50)

const { status, data } = await apiInstance.listInboxEntries(
    workspaceId,
    domainId,
    status,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **status** | **InboxStatus** | Notification status | (optional) defaults to undefined|
| **page** | [**number**] | One-indexed page | (optional) defaults to 1|
| **pageSize** | [**number**] | Entries per page | (optional) defaults to 50|


### Return type

**AmICitedInboxListResponse**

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

# **listWorkspaceInboxEntries**
> AmICitedInboxListResponse listWorkspaceInboxEntries()

Return a filterable, paginated workspace notification feed.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let status: InboxStatus; //Notification status (optional) (default to undefined)
let kindPrefix: string; //Comma-separated notification kind prefixes (optional) (default to undefined)
let page: number; //One-indexed page (optional) (default to 1)
let pageSize: number; //Entries per page (optional) (default to 50)

const { status, data } = await apiInstance.listWorkspaceInboxEntries(
    workspaceId,
    status,
    kindPrefix,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **InboxStatus** | Notification status | (optional) defaults to undefined|
| **kindPrefix** | [**string**] | Comma-separated notification kind prefixes | (optional) defaults to undefined|
| **page** | [**number**] | One-indexed page | (optional) defaults to 1|
| **pageSize** | [**number**] | Entries per page | (optional) defaults to 50|


### Return type

**AmICitedInboxListResponse**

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

# **markAmicitedInboxAllRead**
> Completed markAmicitedInboxAllRead()

Mark every unread notification in the domain as read.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.markAmicitedInboxAllRead(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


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

# **markAmicitedInboxEntryRead**
> AmICitedInboxEntryResponse markAmicitedInboxEntryRead()

Mark a persistent notification as read.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let entryId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)

const { status, data } = await apiInstance.markAmicitedInboxEntryRead(
    entryId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **entryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|


### Return type

**AmICitedInboxEntryResponse**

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

# **markKindsRead**
> Completed markKindsRead()

Mark the domain\'s unread notifications of these kinds as read.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let kind: Array<InboxKind>; //Notification kinds to mark read (default to undefined)

const { status, data } = await apiInstance.markKindsRead(
    workspaceId,
    domainId,
    kind
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **kind** | **Array&lt;InboxKind&gt;** | Notification kinds to mark read | defaults to undefined|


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

# **markWorkspaceAllRead**
> Completed markWorkspaceAllRead()

Mark every unread notification in the workspace as read.

### Example

```typescript
import {
    AmICitedInboxApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedInboxApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.markWorkspaceAllRead(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

