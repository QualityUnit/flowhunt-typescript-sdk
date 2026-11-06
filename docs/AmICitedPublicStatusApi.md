# AmICitedPublicStatusApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**confirmStatusPageSubscription**](#confirmstatuspagesubscription) | **GET** /v2/public/amicited/status/confirm/{confirm_token} | Confirm Status Page Subscription|
|[**getPublicStatusPage**](#getpublicstatuspage) | **GET** /v2/public/amicited/status/{slug} | Get Public Status Page|
|[**subscribePublicStatusPage**](#subscribepublicstatuspage) | **POST** /v2/public/amicited/status/{slug}/subscribe | Subscribe Public Status Page|
|[**unsubscribeStatusPageConfirm**](#unsubscribestatuspageconfirm) | **GET** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Confirm|
|[**unsubscribeStatusPageSubscription**](#unsubscribestatuspagesubscription) | **POST** /v2/public/amicited/status/unsubscribe/{unsubscribe_token} | Unsubscribe Status Page Subscription|

# **confirmStatusPageSubscription**
> string confirmStatusPageSubscription()

Confirm an email subscription from the email link.

### Example

```typescript
import {
    AmICitedPublicStatusApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicStatusApi(configuration);

let confirmToken: string; // (default to undefined)

const { status, data } = await apiInstance.confirmStatusPageSubscription(
    confirmToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **confirmToken** | [**string**] |  | defaults to undefined|


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getPublicStatusPage**
> PublicStatusPageResponse getPublicStatusPage()

Return a published public status page.  Cacheable by browsers and CDNs for the same window the server caches the payload in Redis, so a spike of viewers during an outage collapses onto a few origin reads. ``stale-while-revalidate`` lets a CDN serve the last good copy while it refreshes, keeping the page up even if the origin is slow.

### Example

```typescript
import {
    AmICitedPublicStatusApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicStatusApi(configuration);

let slug: string; // (default to undefined)

const { status, data } = await apiInstance.getPublicStatusPage(
    slug
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **slug** | [**string**] |  | defaults to undefined|


### Return type

**PublicStatusPageResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **subscribePublicStatusPage**
> PublicStatusSubscribeResponse subscribePublicStatusPage(publicStatusSubscribeRequest)

Subscribe an email to status-page incident updates.

### Example

```typescript
import {
    AmICitedPublicStatusApi,
    Configuration,
    PublicStatusSubscribeRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicStatusApi(configuration);

let slug: string; // (default to undefined)
let publicStatusSubscribeRequest: PublicStatusSubscribeRequest; //

const { status, data } = await apiInstance.subscribePublicStatusPage(
    slug,
    publicStatusSubscribeRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **publicStatusSubscribeRequest** | **PublicStatusSubscribeRequest**|  | |
| **slug** | [**string**] |  | defaults to undefined|


### Return type

**PublicStatusSubscribeResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unsubscribeStatusPageConfirm**
> string unsubscribeStatusPageConfirm()

Render a one-click confirm form for the email footer link.  GET must not mutate: email-client and security link prefetchers (Outlook Safe Links, antivirus scanners) fetch footer links on delivery, so a destructive GET would silently unsubscribe confirmed users. The actual delete happens on the POST below, which prefetchers never issue.

### Example

```typescript
import {
    AmICitedPublicStatusApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicStatusApi(configuration);

let unsubscribeToken: string; // (default to undefined)

const { status, data } = await apiInstance.unsubscribeStatusPageConfirm(
    unsubscribeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **unsubscribeToken** | [**string**] |  | defaults to undefined|


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **unsubscribeStatusPageSubscription**
> string unsubscribeStatusPageSubscription()

Delete the subscription (invoked by the confirm form\'s POST).

### Example

```typescript
import {
    AmICitedPublicStatusApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicStatusApi(configuration);

let unsubscribeToken: string; // (default to undefined)

const { status, data } = await apiInstance.unsubscribeStatusPageSubscription(
    unsubscribeToken
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **unsubscribeToken** | [**string**] |  | defaults to undefined|


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/html, application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

