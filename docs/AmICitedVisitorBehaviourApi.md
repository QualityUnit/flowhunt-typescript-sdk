# AmICitedVisitorBehaviourApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getClarityOverview**](#getclarityoverview) | **GET** /v2/amicited/ux-analytics/overview | Get Clarity Overview|
|[**getClarityPageTrend**](#getclaritypagetrend) | **GET** /v2/amicited/ux-analytics/page-trend | Get Clarity Page Trend|
|[**getClarityPages**](#getclaritypages) | **GET** /v2/amicited/ux-analytics/pages | Get Clarity Pages|

# **getClarityOverview**
> AmICitedClarityOverviewResponse getClarityOverview()

Return site behaviour against the previous period, by channel and AI source.

### Example

```typescript
import {
    AmICitedVisitorBehaviourApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedVisitorBehaviourApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getClarityOverview(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedClarityOverviewResponse**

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

# **getClarityPageTrend**
> AmICitedClarityPageTrendResponse getClarityPageTrend()

Return one page\'s daily sessions, AI sessions, friction and reading.

### Example

```typescript
import {
    AmICitedVisitorBehaviourApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedVisitorBehaviourApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let url: string; //A page URL exactly as the page list returns it (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getClarityPageTrend(
    startDate,
    endDate,
    workspaceId,
    domainId,
    url,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **url** | [**string**] | A page URL exactly as the page list returns it | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedClarityPageTrendResponse**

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

# **getClarityPages**
> AmICitedClarityPagesResponse getClarityPages()

Return pages ranked by the visitors their problems cost, with issues.

### Example

```typescript
import {
    AmICitedVisitorBehaviourApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedVisitorBehaviourApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let sort: 'priority' | 'sessions' | 'friction_rate' | 'ai_sessions' | 'scroll_depth'; //priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first (optional) (default to 'priority')
let issue: 'friction_hotspot' | 'friction_regressed' | 'mobile_gap' | 'ai_visitors_leave' | 'script_errors' | 'shallow_scroll'; //Only pages flagged with this issue (optional) (default to undefined)
let search: string; //Only URLs containing this text (optional) (default to undefined)
let limit: number; //Pages per page (optional) (default to 50)
let offset: number; //Pages to skip (optional) (default to 0)

const { status, data } = await apiInstance.getClarityPages(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    sort,
    issue,
    search,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **sort** | [**&#39;priority&#39; | &#39;sessions&#39; | &#39;friction_rate&#39; | &#39;ai_sessions&#39; | &#39;scroll_depth&#39;**]**Array<&#39;priority&#39; &#124; &#39;sessions&#39; &#124; &#39;friction_rate&#39; &#124; &#39;ai_sessions&#39; &#124; &#39;scroll_depth&#39;>** | priority ranks by visitors who hit a frustration signal, counting search and AI visitors twice; scroll_depth puts the least-read pages first; the others order largest first | (optional) defaults to 'priority'|
| **issue** | [**&#39;friction_hotspot&#39; | &#39;friction_regressed&#39; | &#39;mobile_gap&#39; | &#39;ai_visitors_leave&#39; | &#39;script_errors&#39; | &#39;shallow_scroll&#39;**]**Array<&#39;friction_hotspot&#39; &#124; &#39;friction_regressed&#39; &#124; &#39;mobile_gap&#39; &#124; &#39;ai_visitors_leave&#39; &#124; &#39;script_errors&#39; &#124; &#39;shallow_scroll&#39;>** | Only pages flagged with this issue | (optional) defaults to undefined|
| **search** | [**string**] | Only URLs containing this text | (optional) defaults to undefined|
| **limit** | [**number**] | Pages per page | (optional) defaults to 50|
| **offset** | [**number**] | Pages to skip | (optional) defaults to 0|


### Return type

**AmICitedClarityPagesResponse**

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

