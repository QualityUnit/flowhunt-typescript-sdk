# AmICitedBacklinksApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createBacklink**](#createbacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks | Create Backlink|
|[**createBacklinksBulk**](#createbacklinksbulk) | **POST** /v2/amicited/domains/{domain_id}/backlinks/bulk | Create Backlinks Bulk|
|[**deleteBacklink**](#deletebacklink) | **DELETE** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Delete Backlink|
|[**getBacklink**](#getbacklink) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Get Backlink|
|[**getBacklinkOrganicTimeseries**](#getbacklinkorganictimeseries) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-timeseries | Get Backlink Organic Timeseries|
|[**getBacklinkOrganicTotals**](#getbacklinkorganictotals) | **GET** /v2/amicited/domains/{domain_id}/backlinks/organic-totals | Get Backlink Organic Totals|
|[**getBacklinkSourceMetrics**](#getbacklinksourcemetrics) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics | Get Backlink Source Metrics|
|[**getBacklinkTraffic**](#getbacklinktraffic) | **GET** /v2/amicited/domains/{domain_id}/backlinks/traffic | Get Backlink Traffic|
|[**getChecks**](#getchecks) | **GET** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/checks | Get Checks|
|[**getDailyStatus**](#getdailystatus) | **GET** /v2/amicited/domains/{domain_id}/backlinks/daily | Get Daily Status|
|[**listBacklinks**](#listbacklinks) | **GET** /v2/amicited/domains/{domain_id}/backlinks | List Backlinks|
|[**pauseBacklink**](#pausebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/pause | Pause Backlink|
|[**refreshBacklinkSourceMetrics**](#refreshbacklinksourcemetrics) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/source-metrics/refresh | Refresh Backlink Source Metrics|
|[**requestCheck**](#requestcheck) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/check | Request Check|
|[**resumeBacklink**](#resumebacklink) | **POST** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id}/resume | Resume Backlink|
|[**updateBacklink**](#updatebacklink) | **PATCH** /v2/amicited/domains/{domain_id}/backlinks/{backlink_id} | Update Backlink|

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
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBacklinksApi(configuration);

let domainId: string; // (default to undefined)
let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBacklinkOrganicTimeseries(
    domainId,
    startDate,
    endDate,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **listBacklinks**
> BacklinkListResponse listBacklinks()

Return one filtered page of monitored backlinks for a domain.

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
let status: BacklinkStatus; //Current status (optional) (default to undefined)
let issue: BacklinkIssue; //Observed issue (optional) (default to undefined)
let enabled: boolean; //Monitoring switched on (optional) (default to undefined)
let search: string; //Source, destination or anchor substring (optional) (default to undefined)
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
| **issue** | **BacklinkIssue** | Observed issue | (optional) defaults to undefined|
| **enabled** | [**boolean**] | Monitoring switched on | (optional) defaults to undefined|
| **search** | [**string**] | Source, destination or anchor substring | (optional) defaults to undefined|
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

