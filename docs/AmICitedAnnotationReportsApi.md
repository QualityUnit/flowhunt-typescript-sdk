# AmICitedAnnotationReportsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAnnotationReportLedger**](#getannotationreportledger) | **GET** /v2/amicited/annotation-reports/ledger | Get Annotation Report Ledger|
|[**getAnnotationReportRollups**](#getannotationreportrollups) | **GET** /v2/amicited/annotation-reports/rollups | Get Annotation Report Rollups|
|[**getAnnotationReportSummary**](#getannotationreportsummary) | **GET** /v2/amicited/annotation-reports/summary | Get Annotation Report Summary|

# **getAnnotationReportLedger**
> AnnotationReportLedgerResponse getAnnotationReportLedger()

Return one active-annotation ledger page with persisted evaluator evidence.

### Example

```typescript
import {
    AmICitedAnnotationReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let eventFrom: string; //Annotation event date from (optional) (default to undefined)
let eventTo: string; //Annotation event date through (optional) (default to undefined)
let evaluateFrom: string; //Checkpoint date from (optional) (default to undefined)
let evaluateTo: string; //Checkpoint date through (optional) (default to undefined)
let dimension: 'category' | 'channel' | 'metric' | 'directory' | 'creator' | 'period' | 'horizon'; //Roll-up drill-down dimension (optional) (default to undefined)
let bucket: string; //Roll-up drill-down bucket key (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getAnnotationReportLedger(
    workspaceId,
    domainId,
    eventFrom,
    eventTo,
    evaluateFrom,
    evaluateTo,
    dimension,
    bucket,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **eventFrom** | [**string**] | Annotation event date from | (optional) defaults to undefined|
| **eventTo** | [**string**] | Annotation event date through | (optional) defaults to undefined|
| **evaluateFrom** | [**string**] | Checkpoint date from | (optional) defaults to undefined|
| **evaluateTo** | [**string**] | Checkpoint date through | (optional) defaults to undefined|
| **dimension** | [**&#39;category&#39; | &#39;channel&#39; | &#39;metric&#39; | &#39;directory&#39; | &#39;creator&#39; | &#39;period&#39; | &#39;horizon&#39;**]**Array<&#39;category&#39; &#124; &#39;channel&#39; &#124; &#39;metric&#39; &#124; &#39;directory&#39; &#124; &#39;creator&#39; &#124; &#39;period&#39; &#124; &#39;horizon&#39;>** | Roll-up drill-down dimension | (optional) defaults to undefined|
| **bucket** | [**string**] | Roll-up drill-down bucket key | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**AnnotationReportLedgerResponse**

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

# **getAnnotationReportRollups**
> AnnotationReportRollupsResponse getAnnotationReportRollups()

Return historical outcome counts grouped by the requested dimension.

### Example

```typescript
import {
    AmICitedAnnotationReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationReportsApi(configuration);

let dimension: 'category' | 'channel' | 'metric' | 'directory' | 'creator' | 'period' | 'horizon'; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let eventFrom: string; //Annotation event date from (optional) (default to undefined)
let eventTo: string; //Annotation event date through (optional) (default to undefined)
let evaluateFrom: string; //Checkpoint date from (optional) (default to undefined)
let evaluateTo: string; //Checkpoint date through (optional) (default to undefined)

const { status, data } = await apiInstance.getAnnotationReportRollups(
    dimension,
    workspaceId,
    domainId,
    eventFrom,
    eventTo,
    evaluateFrom,
    evaluateTo
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **dimension** | [**&#39;category&#39; | &#39;channel&#39; | &#39;metric&#39; | &#39;directory&#39; | &#39;creator&#39; | &#39;period&#39; | &#39;horizon&#39;**]**Array<&#39;category&#39; &#124; &#39;channel&#39; &#124; &#39;metric&#39; &#124; &#39;directory&#39; &#124; &#39;creator&#39; &#124; &#39;period&#39; &#124; &#39;horizon&#39;>** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **eventFrom** | [**string**] | Annotation event date from | (optional) defaults to undefined|
| **eventTo** | [**string**] | Annotation event date through | (optional) defaults to undefined|
| **evaluateFrom** | [**string**] | Checkpoint date from | (optional) defaults to undefined|
| **evaluateTo** | [**string**] | Checkpoint date through | (optional) defaults to undefined|


### Return type

**AnnotationReportRollupsResponse**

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

# **getAnnotationReportSummary**
> AnnotationReportSummaryResponse getAnnotationReportSummary()

Return historical outcome counts selected by event and/or checkpoint dates.

### Example

```typescript
import {
    AmICitedAnnotationReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnnotationReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let eventFrom: string; //Annotation event date from (optional) (default to undefined)
let eventTo: string; //Annotation event date through (optional) (default to undefined)
let evaluateFrom: string; //Checkpoint date from (optional) (default to undefined)
let evaluateTo: string; //Checkpoint date through (optional) (default to undefined)

const { status, data } = await apiInstance.getAnnotationReportSummary(
    workspaceId,
    domainId,
    eventFrom,
    eventTo,
    evaluateFrom,
    evaluateTo
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **eventFrom** | [**string**] | Annotation event date from | (optional) defaults to undefined|
| **eventTo** | [**string**] | Annotation event date through | (optional) defaults to undefined|
| **evaluateFrom** | [**string**] | Checkpoint date from | (optional) defaults to undefined|
| **evaluateTo** | [**string**] | Checkpoint date through | (optional) defaults to undefined|


### Return type

**AnnotationReportSummaryResponse**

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

