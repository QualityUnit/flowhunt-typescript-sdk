# NotificationSettingsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getNotificationSettings**](#getnotificationsettings) | **GET** /v2/settings/notifications | Get Notification Settings|
|[**listNotificationDeliveries**](#listnotificationdeliveries) | **GET** /v2/settings/notification/deliveries | List Notification Deliveries|
|[**renderNotificationDelivery**](#rendernotificationdelivery) | **GET** /v2/settings/notification/deliveries/{delivery_id}/html | Render Notification Delivery|
|[**updateNotificationSettings**](#updatenotificationsettings) | **PUT** /v2/settings/notifications | Update Notification Settings|

# **getNotificationSettings**
> NotificationSettingsResponse getNotificationSettings()

Get notification settings for the workspace.

### Example

```typescript
import {
    NotificationSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationSettingsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getNotificationSettings(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**NotificationSettingsResponse**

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

# **listNotificationDeliveries**
> NotificationDeliveriesResponse listNotificationDeliveries()

Return the authenticated user\'s notification delivery history.

### Example

```typescript
import {
    NotificationSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationSettingsApi(configuration);

let workspaceId: string; // (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 20)

const { status, data } = await apiInstance.listNotificationDeliveries(
    workspaceId,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 20|


### Return type

**NotificationDeliveriesResponse**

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

# **renderNotificationDelivery**
> NotificationDeliveryHtmlResponse renderNotificationDelivery()

Rebuild one notification delivery for its authenticated recipient.

### Example

```typescript
import {
    NotificationSettingsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationSettingsApi(configuration);

let deliveryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.renderNotificationDelivery(
    deliveryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **deliveryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**NotificationDeliveryHtmlResponse**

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

# **updateNotificationSettings**
> NotificationSettingsResponse updateNotificationSettings(notificationSettingsUpdateRequest)

Update notification frequency, opt-outs, and recipients.

### Example

```typescript
import {
    NotificationSettingsApi,
    Configuration,
    NotificationSettingsUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationSettingsApi(configuration);

let workspaceId: string; // (default to undefined)
let notificationSettingsUpdateRequest: NotificationSettingsUpdateRequest; //

const { status, data } = await apiInstance.updateNotificationSettings(
    workspaceId,
    notificationSettingsUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **notificationSettingsUpdateRequest** | **NotificationSettingsUpdateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**NotificationSettingsResponse**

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

