# AmICitedBacklinksApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkBacklinkAction**](#bulkbacklinkaction) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk-action | Bulk Backlink Action|
|[**createBacklink**](#createbacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink|
|[**createBacklinksBulk**](#createbacklinksbulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk|
|[**deleteBacklink**](#deletebacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink|
|[**getBacklink**](#getbacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink|
|[**getBacklinkOrganicTimeseries**](#getbacklinkorganictimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries|
|[**getBacklinkOrganicTotals**](#getbacklinkorganictotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals|
|[**getBacklinkSourceMetrics**](#getbacklinksourcemetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics|
|[**getBacklinkStatistics**](#getbacklinkstatistics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/statistics | Get Backlink Statistics|
|[**getBacklinkStatusHistory**](#getbacklinkstatushistory) | **GET** /v2/amicited/domains/{domain_id}/backlinks/status-history | Get Backlink Status History|
|[**getBacklinkTraffic**](#getbacklinktraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic|
|[**getChecks**](#getchecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks|
|[**getDailyStatus**](#getdailystatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status|
|[**listBacklinkIds**](#listbacklinkids) | **GET** /v2/amicited/domains/{domain_id}/backlinks/ids | List Backlink Ids|
|[**listBacklinks**](#listbacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks|
|[**pauseBacklink**](#pausebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink|
|[**refreshBacklinkSourceMetrics**](#refreshbacklinksourcemetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics|
|[**requestCheck**](#requestcheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check|
|[**resumeBacklink**](#resumebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink|
|[**updateBacklink**](#updatebacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink|

# **bulkBacklinkAction**
> BacklinkBulkActionResponse bulkBacklinkAction(backlinkBulkActionRequest)

Check, pause, resume, re-schedule or delete the named backlinks.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    BacklinkBulkActionRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let backlinkBulkActionRequest: BacklinkBulkActionRequest; //

const { status, data } = await apiInstance.bulkBacklinkAction(
    domainId,
    workspaceId,
    backlinkBulkActionRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **backlinkBulkActionRequest** | **BacklinkBulkActionRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkBulkActionResponse**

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

# **createBacklink**
> BacklinkSchema createBacklink(backlinkCreateRequest)

Register one backlink for monitoring.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    BacklinkCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let backlinkCreateRequest: BacklinkCreateRequest; //

const { status, data } = await apiInstance.createBacklink(
    domainId,
    workspaceId,
    backlinkCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **backlinkCreateRequest** | **BacklinkCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

# **createBacklinksBulk**
> BacklinkBulkCreateResponse createBacklinksBulk(backlinkBulkCreateRequest)

Register multiple backlinks for monitoring.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    BacklinkBulkCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let backlinkBulkCreateRequest: BacklinkBulkCreateRequest; //

const { status, data } = await apiInstance.createBacklinksBulk(
    domainId,
    workspaceId,
    backlinkBulkCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **backlinkBulkCreateRequest** | **BacklinkBulkCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkBulkCreateResponse**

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

# **deleteBacklink**
> Completed deleteBacklink()

Delete a backlink monitor.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteBacklink(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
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

# **getBacklink**
> BacklinkSchema getBacklink()

Return one monitored backlink.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBacklink(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

# **getBacklinkOrganicTimeseries**
> BacklinkOrganicTimeseriesResponse getBacklinkOrganicTimeseries()

Return daily organic traffic to enabled backlink destinations.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    Issue1
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let status: BacklinkStatus; // (optional) (default to undefined)
let issue: Issue1; // (optional) (default to undefined)
let enabled: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let addedFrom: string; // (optional) (default to undefined)
let addedTo: string; // (optional) (default to undefined)
let change: BacklinkChange; // (optional) (default to undefined)
let changedFrom: string; // (optional) (default to undefined)
let changedTo: string; // (optional) (default to undefined)
let relevancyMin: number; // (optional) (default to undefined)
let relevancyMax: number; // (optional) (default to undefined)
let domainRankMin: number; // (optional) (default to undefined)
let domainRankMax: number; // (optional) (default to undefined)
let lastCheckedFrom: string; // (optional) (default to undefined)
let lastCheckedTo: string; // (optional) (default to undefined)
let linkType: BacklinkLinkTypeFilter; // (optional) (default to undefined)
let fetchMethod: BacklinkFetchMethod; // (optional) (default to undefined)
let checkIntervalSeconds: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.getBacklinkOrganicTimeseries(
    domainId,
    startDate,
    endDate,
    workspaceId,
    status,
    issue,
    enabled,
    search,
    addedFrom,
    addedTo,
    change,
    changedFrom,
    changedTo,
    relevancyMin,
    relevancyMax,
    domainRankMin,
    domainRankMax,
    lastCheckedFrom,
    lastCheckedTo,
    linkType,
    fetchMethod,
    checkIntervalSeconds
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **BacklinkStatus** |  | (optional) defaults to undefined|
| **issue** | **Issue1** |  | (optional) defaults to undefined|
| **enabled** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **addedFrom** | [**string**] |  | (optional) defaults to undefined|
| **addedTo** | [**string**] |  | (optional) defaults to undefined|
| **change** | **BacklinkChange** |  | (optional) defaults to undefined|
| **changedFrom** | [**string**] |  | (optional) defaults to undefined|
| **changedTo** | [**string**] |  | (optional) defaults to undefined|
| **relevancyMin** | [**number**] |  | (optional) defaults to undefined|
| **relevancyMax** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMin** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMax** | [**number**] |  | (optional) defaults to undefined|
| **lastCheckedFrom** | [**string**] |  | (optional) defaults to undefined|
| **lastCheckedTo** | [**string**] |  | (optional) defaults to undefined|
| **linkType** | **BacklinkLinkTypeFilter** |  | (optional) defaults to undefined|
| **fetchMethod** | **BacklinkFetchMethod** |  | (optional) defaults to undefined|
| **checkIntervalSeconds** | [**number**] |  | (optional) defaults to undefined|


### Return type

**BacklinkOrganicTimeseriesResponse**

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

# **getBacklinkOrganicTotals**
> BacklinkTrafficTotalsResponse getBacklinkOrganicTotals()

Return recent organic clicks and impressions per backlink.  Uncapped where ``/traffic`` is capped: this costs one grouped page read per connected organic platform however many backlinks the domain has.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBacklinkOrganicTotals(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkTrafficTotalsResponse**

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

# **getBacklinkSourceMetrics**
> BacklinkSourceMetricsResponse getBacklinkSourceMetrics()

Return DataForSEO metrics for a backlink\'s source URL.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBacklinkSourceMetrics(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSourceMetricsResponse**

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

# **getBacklinkStatistics**
> BacklinkStatisticsResponse getBacklinkStatistics()

Return links added, who added them and status changes over a window.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    Issue1
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let status: BacklinkStatus; // (optional) (default to undefined)
let issue: Issue1; // (optional) (default to undefined)
let enabled: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let addedFrom: string; // (optional) (default to undefined)
let addedTo: string; // (optional) (default to undefined)
let change: BacklinkChange; // (optional) (default to undefined)
let changedFrom: string; // (optional) (default to undefined)
let changedTo: string; // (optional) (default to undefined)
let relevancyMin: number; // (optional) (default to undefined)
let relevancyMax: number; // (optional) (default to undefined)
let domainRankMin: number; // (optional) (default to undefined)
let domainRankMax: number; // (optional) (default to undefined)
let lastCheckedFrom: string; // (optional) (default to undefined)
let lastCheckedTo: string; // (optional) (default to undefined)
let linkType: BacklinkLinkTypeFilter; // (optional) (default to undefined)
let fetchMethod: BacklinkFetchMethod; // (optional) (default to undefined)
let checkIntervalSeconds: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.getBacklinkStatistics(
    domainId,
    startDate,
    endDate,
    workspaceId,
    status,
    issue,
    enabled,
    search,
    addedFrom,
    addedTo,
    change,
    changedFrom,
    changedTo,
    relevancyMin,
    relevancyMax,
    domainRankMin,
    domainRankMax,
    lastCheckedFrom,
    lastCheckedTo,
    linkType,
    fetchMethod,
    checkIntervalSeconds
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **BacklinkStatus** |  | (optional) defaults to undefined|
| **issue** | **Issue1** |  | (optional) defaults to undefined|
| **enabled** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **addedFrom** | [**string**] |  | (optional) defaults to undefined|
| **addedTo** | [**string**] |  | (optional) defaults to undefined|
| **change** | **BacklinkChange** |  | (optional) defaults to undefined|
| **changedFrom** | [**string**] |  | (optional) defaults to undefined|
| **changedTo** | [**string**] |  | (optional) defaults to undefined|
| **relevancyMin** | [**number**] |  | (optional) defaults to undefined|
| **relevancyMax** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMin** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMax** | [**number**] |  | (optional) defaults to undefined|
| **lastCheckedFrom** | [**string**] |  | (optional) defaults to undefined|
| **lastCheckedTo** | [**string**] |  | (optional) defaults to undefined|
| **linkType** | **BacklinkLinkTypeFilter** |  | (optional) defaults to undefined|
| **fetchMethod** | **BacklinkFetchMethod** |  | (optional) defaults to undefined|
| **checkIntervalSeconds** | [**number**] |  | (optional) defaults to undefined|


### Return type

**BacklinkStatisticsResponse**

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

# **getBacklinkStatusHistory**
> BacklinkStatusHistoryResponse getBacklinkStatusHistory()

Return daily backlink counts by status and status-change events.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    Issue1
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let status: BacklinkStatus; // (optional) (default to undefined)
let issue: Issue1; // (optional) (default to undefined)
let enabled: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)
let addedFrom: string; // (optional) (default to undefined)
let addedTo: string; // (optional) (default to undefined)
let change: BacklinkChange; // (optional) (default to undefined)
let changedFrom: string; // (optional) (default to undefined)
let changedTo: string; // (optional) (default to undefined)
let relevancyMin: number; // (optional) (default to undefined)
let relevancyMax: number; // (optional) (default to undefined)
let domainRankMin: number; // (optional) (default to undefined)
let domainRankMax: number; // (optional) (default to undefined)
let lastCheckedFrom: string; // (optional) (default to undefined)
let lastCheckedTo: string; // (optional) (default to undefined)
let linkType: BacklinkLinkTypeFilter; // (optional) (default to undefined)
let fetchMethod: BacklinkFetchMethod; // (optional) (default to undefined)
let checkIntervalSeconds: number; // (optional) (default to undefined)

const { status, data } = await apiInstance.getBacklinkStatusHistory(
    domainId,
    startDate,
    endDate,
    workspaceId,
    status,
    issue,
    enabled,
    search,
    addedFrom,
    addedTo,
    change,
    changedFrom,
    changedTo,
    relevancyMin,
    relevancyMax,
    domainRankMin,
    domainRankMax,
    lastCheckedFrom,
    lastCheckedTo,
    linkType,
    fetchMethod,
    checkIntervalSeconds
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **BacklinkStatus** |  | (optional) defaults to undefined|
| **issue** | **Issue1** |  | (optional) defaults to undefined|
| **enabled** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **addedFrom** | [**string**] |  | (optional) defaults to undefined|
| **addedTo** | [**string**] |  | (optional) defaults to undefined|
| **change** | **BacklinkChange** |  | (optional) defaults to undefined|
| **changedFrom** | [**string**] |  | (optional) defaults to undefined|
| **changedTo** | [**string**] |  | (optional) defaults to undefined|
| **relevancyMin** | [**number**] |  | (optional) defaults to undefined|
| **relevancyMax** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMin** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMax** | [**number**] |  | (optional) defaults to undefined|
| **lastCheckedFrom** | [**string**] |  | (optional) defaults to undefined|
| **lastCheckedTo** | [**string**] |  | (optional) defaults to undefined|
| **linkType** | **BacklinkLinkTypeFilter** |  | (optional) defaults to undefined|
| **fetchMethod** | **BacklinkFetchMethod** |  | (optional) defaults to undefined|
| **checkIntervalSeconds** | [**number**] |  | (optional) defaults to undefined|


### Return type

**BacklinkStatusHistoryResponse**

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

# **getBacklinkTraffic**
> BacklinkTrafficResponse getBacklinkTraffic()

Return organic traffic around each backlink\'s creation date.  Capped by the controller because each id scans the warehouse once per connected organic platform, so an uncapped table page could fan out without bound.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: Array<string>; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBacklinkTraffic(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | **Array&lt;string&gt;** |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkTrafficResponse**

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

# **getChecks**
> BacklinkChecksResponse getChecks()

Return a backlink\'s check history.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 20)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getChecks(
    domainId,
    backlinkId,
    workspaceId,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 20|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**BacklinkChecksResponse**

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

# **getDailyStatus**
> BacklinkDailyStatusResponse getDailyStatus()

Return daily backlink status counts for a domain.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let days: number; // (optional) (default to 30)

const { status, data } = await apiInstance.getDailyStatus(
    domainId,
    workspaceId,
    days
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **days** | [**number**] |  | (optional) defaults to 30|


### Return type

**BacklinkDailyStatusResponse**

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

# **listBacklinkIds**
> BacklinkIdsResponse listBacklinkIds()

Return every id matching the table\'s filters, up to the bulk ceiling.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    Issue
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let status: BacklinkStatus; //Current status (optional) (default to undefined)
let issue: Issue; //Observed issue or any non-empty issue list (optional) (default to undefined)
let enabled: boolean; //Monitoring switched on (optional) (default to undefined)
let search: string; //Source, destination or anchor substring (optional) (default to undefined)
let addedFrom: string; //Added on or after (optional) (default to undefined)
let addedTo: string; //Added on or before (optional) (default to undefined)
let change: BacklinkChange; //A status change recorded by a check (optional) (default to undefined)
let changedFrom: string; //Changed on or after (optional) (default to undefined)
let changedTo: string; //Changed on or before (optional) (default to undefined)
let relevancyMin: number; // (optional) (default to undefined)
let relevancyMax: number; // (optional) (default to undefined)
let domainRankMin: number; //Source domain rank at least (optional) (default to undefined)
let domainRankMax: number; //Source domain rank at most (optional) (default to undefined)
let lastCheckedFrom: string; //Checked on or after (optional) (default to undefined)
let lastCheckedTo: string; //Checked on or before (optional) (default to undefined)
let linkType: BacklinkLinkTypeFilter; //Rel the link was last seen with (optional) (default to undefined)
let fetchMethod: BacklinkFetchMethod; //How the last check read the source page (optional) (default to undefined)
let checkIntervalSeconds: number; // (optional) (default to undefined)
let sort: BacklinkSort; //Ordering (optional) (default to undefined)
let sortOrder: BacklinkSortOrder; //Ordering direction (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listBacklinkIds(
    domainId,
    workspaceId,
    status,
    issue,
    enabled,
    search,
    addedFrom,
    addedTo,
    change,
    changedFrom,
    changedTo,
    relevancyMin,
    relevancyMax,
    domainRankMin,
    domainRankMax,
    lastCheckedFrom,
    lastCheckedTo,
    linkType,
    fetchMethod,
    checkIntervalSeconds,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **BacklinkStatus** | Current status | (optional) defaults to undefined|
| **issue** | **Issue** | Observed issue or any non-empty issue list | (optional) defaults to undefined|
| **enabled** | [**boolean**] | Monitoring switched on | (optional) defaults to undefined|
| **search** | [**string**] | Source, destination or anchor substring | (optional) defaults to undefined|
| **addedFrom** | [**string**] | Added on or after | (optional) defaults to undefined|
| **addedTo** | [**string**] | Added on or before | (optional) defaults to undefined|
| **change** | **BacklinkChange** | A status change recorded by a check | (optional) defaults to undefined|
| **changedFrom** | [**string**] | Changed on or after | (optional) defaults to undefined|
| **changedTo** | [**string**] | Changed on or before | (optional) defaults to undefined|
| **relevancyMin** | [**number**] |  | (optional) defaults to undefined|
| **relevancyMax** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMin** | [**number**] | Source domain rank at least | (optional) defaults to undefined|
| **domainRankMax** | [**number**] | Source domain rank at most | (optional) defaults to undefined|
| **lastCheckedFrom** | [**string**] | Checked on or after | (optional) defaults to undefined|
| **lastCheckedTo** | [**string**] | Checked on or before | (optional) defaults to undefined|
| **linkType** | **BacklinkLinkTypeFilter** | Rel the link was last seen with | (optional) defaults to undefined|
| **fetchMethod** | **BacklinkFetchMethod** | How the last check read the source page | (optional) defaults to undefined|
| **checkIntervalSeconds** | [**number**] |  | (optional) defaults to undefined|
| **sort** | **BacklinkSort** | Ordering | (optional) defaults to undefined|
| **sortOrder** | **BacklinkSortOrder** | Ordering direction | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**BacklinkIdsResponse**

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

# **listBacklinks**
> BacklinkListResponse listBacklinks()

Return one filtered page of monitored backlinks for a domain.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    Issue
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let status: BacklinkStatus; //Current status (optional) (default to undefined)
let issue: Issue; //Observed issue or any non-empty issue list (optional) (default to undefined)
let enabled: boolean; //Monitoring switched on (optional) (default to undefined)
let search: string; //Source, destination or anchor substring (optional) (default to undefined)
let addedFrom: string; //Added on or after (optional) (default to undefined)
let addedTo: string; //Added on or before (optional) (default to undefined)
let change: BacklinkChange; //A status change recorded by a check (optional) (default to undefined)
let changedFrom: string; //Changed on or after (optional) (default to undefined)
let changedTo: string; //Changed on or before (optional) (default to undefined)
let relevancyMin: number; // (optional) (default to undefined)
let relevancyMax: number; // (optional) (default to undefined)
let domainRankMin: number; //Source domain rank at least (optional) (default to undefined)
let domainRankMax: number; //Source domain rank at most (optional) (default to undefined)
let lastCheckedFrom: string; //Checked on or after (optional) (default to undefined)
let lastCheckedTo: string; //Checked on or before (optional) (default to undefined)
let linkType: BacklinkLinkTypeFilter; //Rel the link was last seen with (optional) (default to undefined)
let fetchMethod: BacklinkFetchMethod; //How the last check read the source page (optional) (default to undefined)
let checkIntervalSeconds: number; // (optional) (default to undefined)
let sort: BacklinkSort; //Ordering (optional) (default to undefined)
let sortOrder: BacklinkSortOrder; //Ordering direction (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 50)

const { status, data } = await apiInstance.listBacklinks(
    domainId,
    workspaceId,
    status,
    issue,
    enabled,
    search,
    addedFrom,
    addedTo,
    change,
    changedFrom,
    changedTo,
    relevancyMin,
    relevancyMax,
    domainRankMin,
    domainRankMax,
    lastCheckedFrom,
    lastCheckedTo,
    linkType,
    fetchMethod,
    checkIntervalSeconds,
    sort,
    sortOrder,
    page,
    pageSize
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **status** | **BacklinkStatus** | Current status | (optional) defaults to undefined|
| **issue** | **Issue** | Observed issue or any non-empty issue list | (optional) defaults to undefined|
| **enabled** | [**boolean**] | Monitoring switched on | (optional) defaults to undefined|
| **search** | [**string**] | Source, destination or anchor substring | (optional) defaults to undefined|
| **addedFrom** | [**string**] | Added on or after | (optional) defaults to undefined|
| **addedTo** | [**string**] | Added on or before | (optional) defaults to undefined|
| **change** | **BacklinkChange** | A status change recorded by a check | (optional) defaults to undefined|
| **changedFrom** | [**string**] | Changed on or after | (optional) defaults to undefined|
| **changedTo** | [**string**] | Changed on or before | (optional) defaults to undefined|
| **relevancyMin** | [**number**] |  | (optional) defaults to undefined|
| **relevancyMax** | [**number**] |  | (optional) defaults to undefined|
| **domainRankMin** | [**number**] | Source domain rank at least | (optional) defaults to undefined|
| **domainRankMax** | [**number**] | Source domain rank at most | (optional) defaults to undefined|
| **lastCheckedFrom** | [**string**] | Checked on or after | (optional) defaults to undefined|
| **lastCheckedTo** | [**string**] | Checked on or before | (optional) defaults to undefined|
| **linkType** | **BacklinkLinkTypeFilter** | Rel the link was last seen with | (optional) defaults to undefined|
| **fetchMethod** | **BacklinkFetchMethod** | How the last check read the source page | (optional) defaults to undefined|
| **checkIntervalSeconds** | [**number**] |  | (optional) defaults to undefined|
| **sort** | **BacklinkSort** | Ordering | (optional) defaults to undefined|
| **sortOrder** | **BacklinkSortOrder** | Ordering direction | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 50|


### Return type

**BacklinkListResponse**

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

# **pauseBacklink**
> BacklinkSchema pauseBacklink()

Pause backlink monitoring.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.pauseBacklink(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

# **refreshBacklinkSourceMetrics**
> BacklinkSourceMetricsRefreshResponse refreshBacklinkSourceMetrics()

Queue an asynchronous DataForSEO source URL refresh.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let force: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.refreshBacklinkSourceMetrics(
    domainId,
    backlinkId,
    workspaceId,
    force
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **force** | [**boolean**] |  | (optional) defaults to false|


### Return type

**BacklinkSourceMetricsRefreshResponse**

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

# **requestCheck**
> BacklinkSchema requestCheck()

Schedule an immediate backlink check.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.requestCheck(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

# **resumeBacklink**
> BacklinkSchema resumeBacklink()

Resume backlink monitoring.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.resumeBacklink(
    domainId,
    backlinkId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

# **updateBacklink**
> BacklinkSchema updateBacklink(backlinkUpdateRequest)

Update a backlink monitor\'s mutable settings.

### Example

```typescript
import {
    AmICitedBacklinksApi,
    Configuration,
    BacklinkUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let backlinkId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let backlinkUpdateRequest: BacklinkUpdateRequest; //

const { status, data } = await apiInstance.updateBacklink(
    domainId,
    backlinkId,
    workspaceId,
    backlinkUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **backlinkUpdateRequest** | **BacklinkUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **backlinkId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BacklinkSchema**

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

