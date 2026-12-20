# AmICitedSitemapFreshnessApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getFreshnessChanges**](#getfreshnesschanges) | **GET** /v2/amicited/domains/{domain_id}/freshness/changes | Get Freshness Changes|
|[**getFreshnessDirectories**](#getfreshnessdirectories) | **GET** /v2/amicited/domains/{domain_id}/freshness/directories | Get Freshness Directories|
|[**getFreshnessHosts**](#getfreshnesshosts) | **GET** /v2/amicited/domains/{domain_id}/freshness/hosts | Get Freshness Hosts|
|[**getFreshnessOrganicPositionImpact**](#getfreshnessorganicpositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/organic-position-impact | Get Freshness Organic Position Impact|
|[**getFreshnessPositionImpact**](#getfreshnesspositionimpact) | **GET** /v2/amicited/domains/{domain_id}/freshness/position-impact | Get Freshness Position Impact|
|[**getFreshnessTimeline**](#getfreshnesstimeline) | **GET** /v2/amicited/domains/{domain_id}/freshness/timeline | Get Freshness Timeline|
|[**recheckFreshnessHost**](#recheckfreshnesshost) | **POST** /v2/amicited/domains/{domain_id}/freshness/recheck | Recheck Freshness Host|

# **getFreshnessChanges**
> FreshnessChangesResponse getFreshnessChanges()

Return the URLs one host added or removed on one day.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let host: string; //Host to drill into (must be in scope) (default to undefined)
let day: string; //Calendar day (UTC) to drill into (default to undefined)
let event: 'added' | 'removed' | 'refreshed'; // (optional) (default to undefined)
let limit: number; // (optional) (default to 100)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getFreshnessChanges(
    domainId,
    workspaceId,
    host,
    day,
    event,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **host** | [**string**] | Host to drill into (must be in scope) | defaults to undefined|
| **day** | [**string**] | Calendar day (UTC) to drill into | defaults to undefined|
| **event** | [**&#39;added&#39; | &#39;removed&#39; | &#39;refreshed&#39;**]**Array<&#39;added&#39; &#124; &#39;removed&#39; &#124; &#39;refreshed&#39;>** |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 100|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**FreshnessChangesResponse**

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

# **getFreshnessDirectories**
> FreshnessDirectoriesResponse getFreshnessDirectories()

Return every scoped host\'s subdirectory breakdown at ``depth``.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let depth: number; //Single path depth; omit for the whole tree (treemap) (optional) (default to undefined)
let path: string; //Narrow to one directory prefix (optional) (default to undefined)

const { status, data } = await apiInstance.getFreshnessDirectories(
    domainId,
    workspaceId,
    depth,
    path
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **depth** | [**number**] | Single path depth; omit for the whole tree (treemap) | (optional) defaults to undefined|
| **path** | [**string**] | Narrow to one directory prefix | (optional) defaults to undefined|


### Return type

**FreshnessDirectoriesResponse**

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

# **getFreshnessHosts**
> FreshnessHostsResponse getFreshnessHosts()

Return the freshness-index leaderboard with our domain pinned first.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let days: number; //Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given (optional) (default to 30)
let startDate: string; //First day (UTC) of a custom range; needs end_date (optional) (default to undefined)
let endDate: string; //Last day (UTC) of a custom range of at most 3660 days; overrides days (optional) (default to undefined)

const { status, data } = await apiInstance.getFreshnessHosts(
    domainId,
    workspaceId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **days** | [**number**] | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | (optional) defaults to 30|
| **startDate** | [**string**] | First day (UTC) of a custom range; needs end_date | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day (UTC) of a custom range of at most 3660 days; overrides days | (optional) defaults to undefined|


### Return type

**FreshnessHostsResponse**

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

# **getFreshnessOrganicPositionImpact**
> FreshnessOrganicPositionImpactResponse getFreshnessOrganicPositionImpact()

Page age vs organic search rank for the domain\'s own top pages.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getFreshnessOrganicPositionImpact(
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

**FreshnessOrganicPositionImpactResponse**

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

# **getFreshnessPositionImpact**
> FreshnessPositionImpactResponse getFreshnessPositionImpact()

Page age vs citation rank for every URL cited under this domain.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getFreshnessPositionImpact(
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

**FreshnessPositionImpactResponse**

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

# **getFreshnessTimeline**
> FreshnessTimelineResponse getFreshnessTimeline()

Return the day-by-day sitemap churn for the domain and its competitors.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let days: number; //Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given (optional) (default to 30)
let startDate: string; //First day (UTC) of a custom range; needs end_date (optional) (default to undefined)
let endDate: string; //Last day (UTC) of a custom range of at most 3660 days; overrides days (optional) (default to undefined)

const { status, data } = await apiInstance.getFreshnessTimeline(
    domainId,
    workspaceId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **days** | [**number**] | Preset day range: one of 7, 30, 90, 365, 730; ignored when start_date and end_date are given | (optional) defaults to 30|
| **startDate** | [**string**] | First day (UTC) of a custom range; needs end_date | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day (UTC) of a custom range of at most 3660 days; overrides days | (optional) defaults to undefined|


### Return type

**FreshnessTimelineResponse**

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

# **recheckFreshnessHost**
> FreshnessRecheckResponse recheckFreshnessHost()

Charge a credit and enqueue an immediate re-crawl of one host.  Returns ``409`` **without charging** when the host already ran inside its 23-hour window.

### Example

```typescript
import {
    AmICitedSitemapFreshnessApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSitemapFreshnessApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let host: string; //Host to re-crawl now (must be in scope) (default to undefined)

const { status, data } = await apiInstance.recheckFreshnessHost(
    domainId,
    workspaceId,
    host
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **host** | [**string**] | Host to re-crawl now (must be in scope) | defaults to undefined|


### Return type

**FreshnessRecheckResponse**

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

