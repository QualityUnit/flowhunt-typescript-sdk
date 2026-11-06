# AmICitedReportSchedulesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createReportSchedule**](#createreportschedule) | **POST** /v2/amicited/report-schedules | Create Report Schedule|
|[**deleteReportSchedule**](#deletereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id} | Delete Report Schedule|
|[**leaveReportSchedule**](#leavereportschedule) | **DELETE** /v2/amicited/report-schedules/{schedule_id}/recipients/me | Leave Report Schedule|
|[**listReceivedReportSchedules**](#listreceivedreportschedules) | **GET** /v2/amicited/report-schedules/received | List Received Report Schedules|
|[**listReportSchedules**](#listreportschedules) | **GET** /v2/amicited/report-schedules | List Report Schedules|
|[**sendReportScheduleNow**](#sendreportschedulenow) | **POST** /v2/amicited/report-schedules/{schedule_id}/send | Send Report Schedule Now|
|[**updateReportSchedule**](#updatereportschedule) | **PATCH** /v2/amicited/report-schedules/{schedule_id} | Update Report Schedule|

# **createReportSchedule**
> AmICitedReportScheduleResponse createReportSchedule(amICitedReportScheduleCreateRequest)

Schedule a recurring report email for a domain.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration,
    AmICitedReportScheduleCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let amICitedReportScheduleCreateRequest: AmICitedReportScheduleCreateRequest; //

const { status, data } = await apiInstance.createReportSchedule(
    workspaceId,
    amICitedReportScheduleCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedReportScheduleCreateRequest** | **AmICitedReportScheduleCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedReportScheduleResponse**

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

# **deleteReportSchedule**
> Completed deleteReportSchedule()

Delete a scheduled report email.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let scheduleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteReportSchedule(
    scheduleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduleId** | [**string**] |  | defaults to undefined|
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

# **leaveReportSchedule**
> Completed leaveReportSchedule()

Stop mailing the current user this scheduled report.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let scheduleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.leaveReportSchedule(
    scheduleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduleId** | [**string**] |  | defaults to undefined|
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

# **listReceivedReportSchedules**
> AmICitedReceivedReportScheduleListResponse listReceivedReportSchedules()

Return the scheduled report emails that mail the current user.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listReceivedReportSchedules(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedReceivedReportScheduleListResponse**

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

# **listReportSchedules**
> AmICitedReportScheduleListResponse listReportSchedules()

Return one domain\'s scheduled report emails.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Tracked domain (default to undefined)

const { status, data } = await apiInstance.listReportSchedules(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Tracked domain | defaults to undefined|


### Return type

**AmICitedReportScheduleListResponse**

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

# **sendReportScheduleNow**
> AmICitedReportScheduleSendResponse sendReportScheduleNow()

Send the scheduled email to its recipients now, as a test.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let scheduleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.sendReportScheduleNow(
    scheduleId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **scheduleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedReportScheduleSendResponse**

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

# **updateReportSchedule**
> AmICitedReportScheduleResponse updateReportSchedule(amICitedReportScheduleUpdateRequest)

Edit a scheduled report email.

### Example

```typescript
import {
    AmICitedReportSchedulesApi,
    Configuration,
    AmICitedReportScheduleUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportSchedulesApi(configuration);

let scheduleId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let amICitedReportScheduleUpdateRequest: AmICitedReportScheduleUpdateRequest; //

const { status, data } = await apiInstance.updateReportSchedule(
    scheduleId,
    workspaceId,
    amICitedReportScheduleUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedReportScheduleUpdateRequest** | **AmICitedReportScheduleUpdateRequest**|  | |
| **scheduleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**AmICitedReportScheduleResponse**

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

