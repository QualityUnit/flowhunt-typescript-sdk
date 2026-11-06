# AmICitedStatusPagesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createStatusPage**](#createstatuspage) | **POST** /v2/amicited/uptime/status-pages | Create Status Page|
|[**deleteStatusPage**](#deletestatuspage) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id} | Delete Status Page|
|[**deleteStatusPageSubscriber**](#deletestatuspagesubscriber) | **DELETE** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers/{subscriber_id} | Delete Status Page Subscriber|
|[**getStatusPage**](#getstatuspage) | **GET** /v2/amicited/uptime/status-pages/{status_page_id} | Get Status Page|
|[**listStatusPageSubscribers**](#liststatuspagesubscribers) | **GET** /v2/amicited/uptime/status-pages/{status_page_id}/subscribers | List Status Page Subscribers|
|[**listStatusPages**](#liststatuspages) | **GET** /v2/amicited/uptime/status-pages | List Status Pages|
|[**updateStatusPage**](#updatestatuspage) | **PATCH** /v2/amicited/uptime/status-pages/{status_page_id} | Update Status Page|

# **createStatusPage**
> StatusPageSchema createStatusPage(statusPageCreateRequest)

Create a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration,
    StatusPageCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let statusPageCreateRequest: StatusPageCreateRequest; //

const { status, data } = await apiInstance.createStatusPage(
    workspaceId,
    statusPageCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageCreateRequest** | **StatusPageCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**StatusPageSchema**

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

# **deleteStatusPage**
> Completed deleteStatusPage()

Delete a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let statusPageId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteStatusPage(
    statusPageId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageId** | [**string**] |  | defaults to undefined|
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

# **deleteStatusPageSubscriber**
> Completed deleteStatusPageSubscriber()

Delete a subscriber from a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let statusPageId: string; // (default to undefined)
let subscriberId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteStatusPageSubscriber(
    statusPageId,
    subscriberId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageId** | [**string**] |  | defaults to undefined|
| **subscriberId** | [**string**] |  | defaults to undefined|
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

# **getStatusPage**
> StatusPageSchema getStatusPage()

Return a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let statusPageId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getStatusPage(
    statusPageId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**StatusPageSchema**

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

# **listStatusPageSubscribers**
> StatusPageSubscriberListResponse listStatusPageSubscribers()

Return subscribers for a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let statusPageId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listStatusPageSubscribers(
    statusPageId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**StatusPageSubscriberListResponse**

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

# **listStatusPages**
> StatusPageListResponse listStatusPages()

Return status pages configured in the workspace.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listStatusPages(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**StatusPageListResponse**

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

# **updateStatusPage**
> StatusPageSchema updateStatusPage(statusPageUpdateRequest)

Update a status page.

### Example

```typescript
import {
    AmICitedStatusPagesApi,
    Configuration,
    StatusPageUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedStatusPagesApi(configuration);

let statusPageId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let statusPageUpdateRequest: StatusPageUpdateRequest; //

const { status, data } = await apiInstance.updateStatusPage(
    statusPageId,
    workspaceId,
    statusPageUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **statusPageUpdateRequest** | **StatusPageUpdateRequest**|  | |
| **statusPageId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**StatusPageSchema**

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

