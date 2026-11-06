# EmailMarketingApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**confirmMarketingUnsubscribe**](#confirmmarketingunsubscribe) | **GET** /v2/public/email-marketing/unsubscribe/{token} | Confirm Marketing Unsubscribe|
|[**getMarketingConsent**](#getmarketingconsent) | **GET** /v2/email-marketing/consent | Get Marketing Consent|
|[**importContactList**](#importcontactlist) | **POST** /v2/email-marketing/lists | Import Contact List|
|[**importMarketingOptOuts**](#importmarketingoptouts) | **POST** /v2/email-marketing/opt-outs | Import Marketing Opt Outs|
|[**launchSend**](#launchsend) | **POST** /v2/email-marketing/sends | Launch Send|
|[**listContactLists**](#listcontactlists) | **GET** /v2/email-marketing/lists | List Contact Lists|
|[**listSendDeliveries**](#listsenddeliveries) | **GET** /v2/email-marketing/sends/{send_id}/deliveries | List Send Deliveries|
|[**listSends**](#listsends) | **GET** /v2/email-marketing/sends | List Sends|
|[**previewSendAudience**](#previewsendaudience) | **POST** /v2/email-marketing/sends/preview | Preview Send Audience|
|[**setMarketingConsent**](#setmarketingconsent) | **PUT** /v2/email-marketing/consent | Set Marketing Consent|
|[**unsubscribeMarketing**](#unsubscribemarketing) | **POST** /v2/public/email-marketing/unsubscribe/{token} | Unsubscribe Marketing|

# **confirmMarketingUnsubscribe**
> string confirmMarketingUnsubscribe()

Render the confirm form; GET never unsubscribes.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let token: string; // (default to undefined)

const { status, data } = await apiInstance.confirmMarketingUnsubscribe(
    token
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] |  | defaults to undefined|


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

# **getMarketingConsent**
> MarketingConsentResponse getMarketingConsent()

Whether the caller receives FlowHunt marketing email.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

const { status, data } = await apiInstance.getMarketingConsent();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**MarketingConsentResponse**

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

# **importContactList**
> ContactListImportResponse importContactList(contactListImportRequest)

Store pasted or uploaded addresses as a new named contact list.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration,
    ContactListImportRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)
let contactListImportRequest: ContactListImportRequest; //

const { status, data } = await apiInstance.importContactList(
    workspaceId,
    contactListImportRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **contactListImportRequest** | **ContactListImportRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ContactListImportResponse**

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

# **importMarketingOptOuts**
> OptOutImportResponse importMarketingOptOuts(addressListRequest)

Mark pasted addresses as unsubscribed from this workspace\'s marketing.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration,
    AddressListRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)
let addressListRequest: AddressListRequest; //

const { status, data } = await apiInstance.importMarketingOptOuts(
    workspaceId,
    addressListRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **addressListRequest** | **AddressListRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**OptOutImportResponse**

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

# **launchSend**
> SendLaunchResponse launchSend(sendLaunchRequest)

Queue a send to its audience; the emails go out in the background.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration,
    SendLaunchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)
let sendLaunchRequest: SendLaunchRequest; //

const { status, data } = await apiInstance.launchSend(
    workspaceId,
    sendLaunchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sendLaunchRequest** | **SendLaunchRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**SendLaunchResponse**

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

# **listContactLists**
> Array<ContactListResponse> listContactLists()

Every contact list of the workspace, newest first.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listContactLists(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<ContactListResponse>**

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

# **listSendDeliveries**
> Array<SendDeliveryResponse> listSendDeliveries()

One send\'s recipients and how each email ended.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let sendId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listSendDeliveries(
    sendId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sendId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SendDeliveryResponse>**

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

# **listSends**
> Array<SendSummaryResponse> listSends()

The newest sends first, with their deliveries counted by status.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listSends(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SendSummaryResponse>**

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

# **previewSendAudience**
> SendAudienceResponse previewSendAudience(sendAudiencePreviewRequest)

Who a send would reach and who it would leave out. Writes nothing.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration,
    SendAudiencePreviewRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let workspaceId: string; // (default to undefined)
let sendAudiencePreviewRequest: SendAudiencePreviewRequest; //

const { status, data } = await apiInstance.previewSendAudience(
    workspaceId,
    sendAudiencePreviewRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sendAudiencePreviewRequest** | **SendAudiencePreviewRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**SendAudienceResponse**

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

# **setMarketingConsent**
> MarketingConsentResponse setMarketingConsent(marketingConsentRequest)

Opt the caller in or out of FlowHunt marketing email.

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration,
    MarketingConsentRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let marketingConsentRequest: MarketingConsentRequest; //

const { status, data } = await apiInstance.setMarketingConsent(
    marketingConsentRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **marketingConsentRequest** | **MarketingConsentRequest**|  | |


### Return type

**MarketingConsentResponse**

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

# **unsubscribeMarketing**
> string unsubscribeMarketing()

Unsubscribe the token\'s contact (confirm form or one-click POST).

### Example

```typescript
import {
    EmailMarketingApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new EmailMarketingApi(configuration);

let token: string; // (default to undefined)

const { status, data } = await apiInstance.unsubscribeMarketing(
    token
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **token** | [**string**] |  | defaults to undefined|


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

