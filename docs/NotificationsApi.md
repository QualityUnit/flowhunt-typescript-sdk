# NotificationsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**cancelNotificationQueueForWorkspace**](#cancelnotificationqueueforworkspace) | **DELETE** /v2/notifications/queue/workspaces/{target_workspace_id} | Cancel Notification Queue For Workspace|
|[**createSequenceStep**](#createsequencestep) | **POST** /v2/notifications/marketing/sequence/steps | Create Sequence Step|
|[**deleteNotificationDelivery**](#deletenotificationdelivery) | **DELETE** /v2/notifications/queue/history/{delivery_id} | Delete Notification Delivery|
|[**deleteSequenceStep**](#deletesequencestep) | **DELETE** /v2/notifications/marketing/sequence/steps/{step_id} | Delete Sequence Step|
|[**getDigestTrophy**](#getdigesttrophy) | **GET** /v2/public/notifications/digest-trophy.png | Get Digest Trophy|
|[**getMarketingAccess**](#getmarketingaccess) | **GET** /v2/notifications/marketing/access | Get Marketing Access|
|[**listNotificationDeliveryHistory**](#listnotificationdeliveryhistory) | **GET** /v2/notifications/queue/history | List Notification Delivery History|
|[**listNotificationDeliveryHistoryDaily**](#listnotificationdeliveryhistorydaily) | **GET** /v2/notifications/queue/history/daily | List Notification Delivery History Daily|
|[**listNotificationQueueRecipients**](#listnotificationqueuerecipients) | **GET** /v2/notifications/queue/workspaces/{target_workspace_id}/recipients | List Notification Queue Recipients|
|[**listSequenceSteps**](#listsequencesteps) | **GET** /v2/notifications/marketing/sequence/steps | List Sequence Steps|
|[**previewNotificationEmail**](#previewnotificationemail) | **POST** /v2/notifications/queue/preview | Preview Notification Email|
|[**renderCampaignDraft**](#rendercampaigndraft) | **POST** /v2/notifications/marketing/render | Render Campaign Draft|
|[**renderNotificationDeliveryHistoryEmail**](#rendernotificationdeliveryhistoryemail) | **GET** /v2/notifications/queue/history/{delivery_id}/email | Render Notification Delivery History Email|
|[**searchUsersForMarketing**](#searchusersformarketing) | **GET** /v2/notifications/search/users | Search Users For Marketing|
|[**searchWorkspacesForMarketing**](#searchworkspacesformarketing) | **GET** /v2/notifications/search/workspaces | Search Workspaces For Marketing|
|[**sendMarketingTestEmail**](#sendmarketingtestemail) | **POST** /v2/notifications/marketing/send-test | Send Marketing Test Email|
|[**summarizeNotificationQueue**](#summarizenotificationqueue) | **GET** /v2/notifications/queue/workspaces | Summarize Notification Queue|
|[**updateSequenceStep**](#updatesequencestep) | **PUT** /v2/notifications/marketing/sequence/steps/{step_id} | Update Sequence Step|

# **cancelNotificationQueueForWorkspace**
> QueueCancelledResponse cancelNotificationQueueForWorkspace()

Cancel everything queued for one workspace, so none of it is sent.  ``target_workspace_id`` is the workspace being cancelled; ``workspace_id`` stays the caller\'s own context, as on every sibling route.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let targetWorkspaceId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.cancelNotificationQueueForWorkspace(
    targetWorkspaceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **targetWorkspaceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**QueueCancelledResponse**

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

# **createSequenceStep**
> SequenceStepResponse createSequenceStep(sequenceStepRequest)

Add one email to the sign-up sequence.

### Example

```typescript
import {
    NotificationsApi,
    Configuration,
    SequenceStepRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let sequenceStepRequest: SequenceStepRequest; //

const { status, data } = await apiInstance.createSequenceStep(
    workspaceId,
    sequenceStepRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sequenceStepRequest** | **SequenceStepRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**SequenceStepResponse**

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

# **deleteNotificationDelivery**
> deleteNotificationDelivery()

Remove one row from the delivery history.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let deliveryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteNotificationDelivery(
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

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteSequenceStep**
> deleteSequenceStep()

Remove one email from the sign-up sequence.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let stepId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteSequenceStep(
    stepId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **stepId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getDigestTrophy**
> getDigestTrophy()

Serve the signed trophy PNG for a digest\'s domain list.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let d: string; // (default to undefined)
let s: string; // (default to undefined)
let n: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getDigestTrophy(
    d,
    s,
    n
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **d** | [**string**] |  | defaults to undefined|
| **s** | [**string**] |  | defaults to undefined|
| **n** | [**string**] |  | (optional) defaults to undefined|


### Return type

void (empty response body)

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

# **getMarketingAccess**
> MarketingAccessResponse getMarketingAccess()

Whether the caller may use the Email Marketing console.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getMarketingAccess(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**MarketingAccessResponse**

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

# **listNotificationDeliveryHistory**
> Array<DeliveryHistoryResponse> listNotificationDeliveryHistory()

What the dispatcher did lately — sends, failures and suppressions.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let search: string; // (optional) (default to undefined)
let targetWorkspaceId: string; // (optional) (default to undefined)
let status: NotificationDeliveryStatus; // (optional) (default to undefined)

const { status, data } = await apiInstance.listNotificationDeliveryHistory(
    workspaceId,
    search,
    targetWorkspaceId,
    status
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **targetWorkspaceId** | [**string**] |  | (optional) defaults to undefined|
| **status** | **NotificationDeliveryStatus** |  | (optional) defaults to undefined|


### Return type

**Array<DeliveryHistoryResponse>**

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

# **listNotificationDeliveryHistoryDaily**
> Array<DeliveryDailyCountResponse> listNotificationDeliveryHistoryDaily()

Dispatch outcomes per day over the retention window, for the chart.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let search: string; // (optional) (default to undefined)
let targetWorkspaceId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.listNotificationDeliveryHistoryDaily(
    workspaceId,
    search,
    targetWorkspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **targetWorkspaceId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**Array<DeliveryDailyCountResponse>**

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

# **listNotificationQueueRecipients**
> Array<QueueRecipientResponse> listNotificationQueueRecipients()

The pending recipients behind one queue row, with each one\'s next send.  ``target_workspace_id`` is the workspace being expanded; ``workspace_id`` stays the caller\'s own context, as on every sibling route.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let targetWorkspaceId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listNotificationQueueRecipients(
    targetWorkspaceId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **targetWorkspaceId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<QueueRecipientResponse>**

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

# **listSequenceSteps**
> Array<SequenceStepResponse> listSequenceSteps()

The sign-up sequence, earliest day first.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listSequenceSteps(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**Array<SequenceStepResponse>**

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

# **previewNotificationEmail**
> EmailPreviewResponse previewNotificationEmail(marketingAudienceRequest)

Render the email a target would receive right now, without sending it.

### Example

```typescript
import {
    NotificationsApi,
    Configuration,
    MarketingAudienceRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let marketingAudienceRequest: MarketingAudienceRequest; //

const { status, data } = await apiInstance.previewNotificationEmail(
    workspaceId,
    marketingAudienceRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **marketingAudienceRequest** | **MarketingAudienceRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**EmailPreviewResponse**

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

# **renderCampaignDraft**
> CampaignRenderResponse renderCampaignDraft(campaignRenderRequest)

Render an unqueued draft. Nothing is queued, sent or stored.

### Example

```typescript
import {
    NotificationsApi,
    Configuration,
    CampaignRenderRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let campaignRenderRequest: CampaignRenderRequest; //

const { status, data } = await apiInstance.renderCampaignDraft(
    workspaceId,
    campaignRenderRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **campaignRenderRequest** | **CampaignRenderRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**CampaignRenderResponse**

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

# **renderNotificationDeliveryHistoryEmail**
> EmailPreviewResponse renderNotificationDeliveryHistoryEmail()

Rebuild exactly the email one past delivery sent, for the console.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let deliveryId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.renderNotificationDeliveryHistoryEmail(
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

**EmailPreviewResponse**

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

# **searchUsersForMarketing**
> Array<UserSearchResultResponse> searchUsersForMarketing()

Typeahead over users, by email or name. Admin-gated: exposes emails.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let term: string; // (optional) (default to '')

const { status, data } = await apiInstance.searchUsersForMarketing(
    workspaceId,
    term
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **term** | [**string**] |  | (optional) defaults to ''|


### Return type

**Array<UserSearchResultResponse>**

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

# **searchWorkspacesForMarketing**
> Array<WorkspaceOptionResponse> searchWorkspacesForMarketing()

Typeahead over workspaces, by name or owner email.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let term: string; // (optional) (default to '')

const { status, data } = await apiInstance.searchWorkspacesForMarketing(
    workspaceId,
    term
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **term** | [**string**] |  | (optional) defaults to ''|


### Return type

**Array<WorkspaceOptionResponse>**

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

# **sendMarketingTestEmail**
> sendMarketingTestEmail(marketingTestSendRequest)

Email a composed message to one test address and nobody else.

### Example

```typescript
import {
    NotificationsApi,
    Configuration,
    MarketingTestSendRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let marketingTestSendRequest: MarketingTestSendRequest; //

const { status, data } = await apiInstance.sendMarketingTestEmail(
    workspaceId,
    marketingTestSendRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **marketingTestSendRequest** | **MarketingTestSendRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

void (empty response body)

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **summarizeNotificationQueue**
> Array<WorkspaceQueueSummaryResponse> summarizeNotificationQueue()

The queue grouped by workspace, searchable by name or owner email.

### Example

```typescript
import {
    NotificationsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let workspaceId: string; // (default to undefined)
let search: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.summarizeNotificationQueue(
    workspaceId,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|


### Return type

**Array<WorkspaceQueueSummaryResponse>**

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

# **updateSequenceStep**
> SequenceStepResponse updateSequenceStep(sequenceStepRequest)

Change the day or content of one sign-up sequence email.

### Example

```typescript
import {
    NotificationsApi,
    Configuration,
    SequenceStepRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new NotificationsApi(configuration);

let stepId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let sequenceStepRequest: SequenceStepRequest; //

const { status, data } = await apiInstance.updateSequenceStep(
    stepId,
    workspaceId,
    sequenceStepRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sequenceStepRequest** | **SequenceStepRequest**|  | |
| **stepId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**SequenceStepResponse**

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

