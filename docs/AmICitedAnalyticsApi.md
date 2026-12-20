# AmICitedAnalyticsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**compareUrlCitationAnalysis**](#compareurlcitationanalysis) | **POST** /v2/amicited/analytics/prompt-citation-analysis/compare | Compare Url Citation Analysis|
|[**getCitationsTimeseries**](#getcitationstimeseries) | **GET** /v2/amicited/analytics/citations-timeseries | Get Citations Timeseries|
|[**getDashboardMetrics**](#getdashboardmetrics) | **GET** /v2/amicited/analytics/dashboard-metrics | Get Dashboard Metrics|
|[**getDomainSemanticMap**](#getdomainsemanticmap) | **GET** /v2/amicited/analytics/domain-semantic-map | Get Domain Semantic Map|
|[**getDomainSemanticMapStatus**](#getdomainsemanticmapstatus) | **GET** /v2/amicited/analytics/domain-semantic-map/status | Get Domain Semantic Map Status|
|[**getObservedAds**](#getobservedads) | **GET** /v2/amicited/analytics/observed-ads | Get Observed Ads|
|[**getPromptCitationAnalysis**](#getpromptcitationanalysis) | **GET** /v2/amicited/analytics/prompt-citation-analysis | Get Prompt Citation Analysis|
|[**getPromptCitationReport**](#getpromptcitationreport) | **GET** /v2/amicited/analytics/prompt-citation-analysis/report | Get Prompt Citation Report|
|[**getPromptCitedPageChanges**](#getpromptcitedpagechanges) | **GET** /v2/amicited/analytics/prompt-cited-page-changes | Get Prompt Cited Page Changes|
|[**getPromptDetail**](#getpromptdetail) | **GET** /v2/amicited/analytics/prompt-detail | Get Prompt Detail|
|[**getPromptResponseHistory**](#getpromptresponsehistory) | **GET** /v2/amicited/analytics/prompt-response-history | Get Prompt Response History|
|[**getPromptSemanticMap**](#getpromptsemanticmap) | **GET** /v2/amicited/analytics/prompt-semantic-map | Get Prompt Semantic Map|
|[**getPromptSemanticMapStatus**](#getpromptsemanticmapstatus) | **GET** /v2/amicited/analytics/prompt-semantic-map/status | Get Prompt Semantic Map Status|
|[**getPromptsMetrics**](#getpromptsmetrics) | **GET** /v2/amicited/analytics/prompts-metrics | Get Prompts Metrics|
|[**getSetupStatus**](#getsetupstatus) | **GET** /v2/amicited/analytics/setup-status | Get Setup Status|
|[**getShoppingMetrics**](#getshoppingmetrics) | **GET** /v2/amicited/analytics/shopping | Get Shopping Metrics|
|[**getSourceDetail**](#getsourcedetail) | **GET** /v2/amicited/analytics/source-detail | Get Source Detail|
|[**getSourceGroups**](#getsourcegroups) | **GET** /v2/amicited/analytics/sources-metrics/groups | Get Source Groups|
|[**getSourceUrls**](#getsourceurls) | **GET** /v2/amicited/analytics/sources-metrics/urls | Get Source Urls|
|[**getSourcesMetrics**](#getsourcesmetrics) | **GET** /v2/amicited/analytics/sources-metrics | Get Sources Metrics|
|[**listPromptCitationReports**](#listpromptcitationreports) | **GET** /v2/amicited/analytics/prompt-citation-analysis/reports | List Prompt Citation Reports|
|[**regenerateDomainSemanticMap**](#regeneratedomainsemanticmap) | **POST** /v2/amicited/analytics/domain-semantic-map/regenerate | Regenerate Domain Semantic Map|
|[**regeneratePromptSemanticMap**](#regeneratepromptsemanticmap) | **POST** /v2/amicited/analytics/prompt-semantic-map/regenerate | Regenerate Prompt Semantic Map|

# **compareUrlCitationAnalysis**
> CompareUrlResponse compareUrlCitationAnalysis(compareUrlRequest)

Crawl + embed an arbitrary URL and compare it to a prompt\'s cited cloud (#6431, Deliverable B — the standalone \"Compare any URL\" report).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration,
    CompareUrlRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let compareUrlRequest: CompareUrlRequest; //

const { status, data } = await apiInstance.compareUrlCitationAnalysis(
    compareUrlRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **compareUrlRequest** | **CompareUrlRequest**|  | |


### Return type

**CompareUrlResponse**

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

# **getCitationsTimeseries**
> AmICitedCitationsTimeseriesResponse getCitationsTimeseries()

Per-day citation share for the brand-domain + top-N other cited sources.  This is the data feed for the \"visibility-over-time\" chart on the dashboard. We use citation share as a visibility proxy because FlowHunt doesn\'t ingest scraped AI responses with brand-mention extraction (the way ai-tracker does via Elasticsearch); citations are the most faithful signal we have in ``amicited_sources``.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let topN: number; //How many of the top-cited source domains to include alongside the brand\'s own domain. (optional) (default to 5)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)

const { status, data } = await apiInstance.getCitationsTimeseries(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    topN,
    provider,
    country,
    tagId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **topN** | [**number**] | How many of the top-cited source domains to include alongside the brand\&#39;s own domain. | (optional) defaults to 5|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|


### Return type

**AmICitedCitationsTimeseriesResponse**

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

# **getDashboardMetrics**
> AmICitedDashboardMetricsResponse getDashboardMetrics()

Full metric payload for the redesigned AmICited dashboard.  One round-trip returns every figure the dashboard renders, all computed from real data (Elasticsearch citations + Postgres prompts/response-usage): KPIs with period-over-period deltas, provider/platform breakdown, the citation-share-over-time series, top cited sources, competitor share of voice, a per-prompt panel, recent brand citations, and the 48h visibility ribbon. Sentiment is intentionally omitted (no text-level signal yet).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let recentLimit: number; // (optional) (default to 8)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)

const { status, data } = await apiInstance.getDashboardMetrics(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    recentLimit,
    provider,
    country,
    tagId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **recentLimit** | [**number**] |  | (optional) defaults to 8|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|


### Return type

**AmICitedDashboardMetricsResponse**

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

# **getDomainSemanticMap**
> DomainSemanticMapResponse getDomainSemanticMap()

Return the domain-wide 2D semantic map: clustered prompts, their fan-out queries, and cited page titles.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to map (default to undefined)

const { status, data } = await apiInstance.getDomainSemanticMap(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to map | defaults to undefined|


### Return type

**DomainSemanticMapResponse**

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

# **getDomainSemanticMapStatus**
> DomainSemanticMapStatusResponse getDomainSemanticMapStatus()

Return only the domain map\'s generation status (cheap poll, no points).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to map (default to undefined)

const { status, data } = await apiInstance.getDomainSemanticMapStatus(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to map | defaults to undefined|


### Return type

**DomainSemanticMapStatusResponse**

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

# **getObservedAds**
> AmICitedObservedAdsResponse getObservedAds()

Sponsored placements competitors ran on this domain\'s tracked prompts.  Read from the ads stored with each scraped response (issue #7202), so it needs no ad-platform integration — this is what our own scrapes observed. Each occurrence carries the prompt it appeared on so the view can link back.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let limit: number; //Max ad occurrences. (optional) (default to 200)

const { status, data } = await apiInstance.getObservedAds(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to report on | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **limit** | [**number**] | Max ad occurrences. | (optional) defaults to 200|


### Return type

**AmICitedObservedAdsResponse**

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

# **getPromptCitationAnalysis**
> CitationAnalysisResponse getPromptCitationAnalysis()

Semantic citation analysis of a prompt\'s cited sources (#6431, panel A).  Reads vectors already cached by the semantic-map pipeline; generate the prompt\'s semantic map first to warm them.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let promptId: string; //Prompt to analyze (default to undefined)

const { status, data } = await apiInstance.getPromptCitationAnalysis(
    workspaceId,
    domainId,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **promptId** | [**string**] | Prompt to analyze | defaults to undefined|


### Return type

**CitationAnalysisResponse**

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

# **getPromptCitationReport**
> CompareUrlResponse getPromptCitationReport()

Load a previously stored Compare-any-URL report by its analyzed URL.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let promptId: string; //Prompt the report belongs to (default to undefined)
let url: string; //The analyzed URL to load the stored report for (default to undefined)

const { status, data } = await apiInstance.getPromptCitationReport(
    workspaceId,
    domainId,
    promptId,
    url
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **promptId** | [**string**] | Prompt the report belongs to | defaults to undefined|
| **url** | [**string**] | The analyzed URL to load the stored report for | defaults to undefined|


### Return type

**CompareUrlResponse**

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

# **getPromptCitedPageChanges**
> AmICitedCitedPageChangesResponse getPromptCitedPageChanges()

Content changes on the competitor pages AI answers cited for a prompt in the window, each between the two measurements that found it, with the page signals that moved most.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the prompt belongs to (default to undefined)
let promptId: string; //Prompt whose cited pages to read (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptCitedPageChanges(
    workspaceId,
    domainId,
    promptId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the prompt belongs to | defaults to undefined|
| **promptId** | [**string**] | Prompt whose cited pages to read | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|


### Return type

**AmICitedCitedPageChangesResponse**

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

# **getPromptDetail**
> AmICitedPromptDetailResponse getPromptDetail()

Per-prompt detail for the Prompts page detail view — the latest answer and cited sources per provider, the brand-mention ranking, a mentions-over-time trend, and headline totals (visibility, avg position, citations, engines). All from real ES data; sentiment is omitted.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the prompt belongs to (default to undefined)
let promptId: string; //Prompt to detail (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptDetail(
    workspaceId,
    domainId,
    promptId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the prompt belongs to | defaults to undefined|
| **promptId** | [**string**] | Prompt to detail | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|


### Return type

**AmICitedPromptDetailResponse**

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

# **getPromptResponseHistory**
> AmICitedPromptResponseHistoryResponse getPromptResponseHistory()

Browsable history of scraped AI answers for one (prompt, provider) over the last ``days``, newest first. Feeds the prompt-detail response panel\'s scrubbable timeline (issue #7002). ``GoogleSearch`` (raw SERP) is readable here but stays excluded from aggregate citation metrics upstream.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the prompt belongs to (default to undefined)
let promptId: string; //Prompt to detail (default to undefined)
let provider: string; //AI engine whose answer history to browse (e.g. \'chatgpt\', \'google_ai_overview\', \'GoogleSearch\'). (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptResponseHistory(
    workspaceId,
    domainId,
    promptId,
    provider,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the prompt belongs to | defaults to undefined|
| **promptId** | [**string**] | Prompt to detail | defaults to undefined|
| **provider** | [**string**] | AI engine whose answer history to browse (e.g. \&#39;chatgpt\&#39;, \&#39;google_ai_overview\&#39;, \&#39;GoogleSearch\&#39;). | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|


### Return type

**AmICitedPromptResponseHistoryResponse**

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

# **getPromptSemanticMap**
> SemanticMapResponse getPromptSemanticMap()

Return a prompt\'s generated semantic scatter map.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let promptId: string; //Prompt to map (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day (UTC) of a custom range; needs end_date (optional) (default to undefined)
let endDate: string; //Last day (UTC) of a custom range of at most 3660 days; overrides days (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptSemanticMap(
    workspaceId,
    domainId,
    promptId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **promptId** | [**string**] | Prompt to map | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day (UTC) of a custom range; needs end_date | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day (UTC) of a custom range of at most 3660 days; overrides days | (optional) defaults to undefined|


### Return type

**SemanticMapResponse**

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

# **getPromptSemanticMapStatus**
> SemanticMapStatusResponse getPromptSemanticMapStatus()

Return only a prompt map\'s generation status (cheap poll, no points).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let promptId: string; //Prompt to map (default to undefined)

const { status, data } = await apiInstance.getPromptSemanticMapStatus(
    workspaceId,
    domainId,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **promptId** | [**string**] | Prompt to map | defaults to undefined|


### Return type

**SemanticMapStatusResponse**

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

# **getPromptsMetrics**
> AmICitedPromptsMetricsResponse getPromptsMetrics()

Per-prompt metrics for the Prompts page — each tracked prompt\'s brand citations, share of voice, engines, runs and rank, plus header stats and the brand-voice share-of-voice list. All from real ES + PG data.  ``prompts`` is one page of ``limit`` rows at ``offset`` and ``total`` counts every prompt the filters match. ``stats`` and ``sov`` describe the whole query rather than the page: they ignore ``status`` / ``schedule`` / ``article`` / ``intent``, and they come back with the first page only, so both are null whenever ``offset`` is above zero.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)
let search: string; //Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters. (optional) (default to undefined)
let limit: number; //How many prompt rows to return. Defaults to the whole set. (optional) (default to 500)
let offset: number; //Row offset the page starts at. (optional) (default to 0)
let status: 'cited' | 'missing' | 'processing' | 'failed'; //Restrict the returned rows to one citation outcome (\'cited\', \'missing\') or scrape-lifecycle state (\'processing\', \'failed\'). Omit for all. Does not affect the header stats. (optional) (default to undefined)
let schedule: AmICitedPromptSchedule; //Restrict the returned rows to one scan cadence (e.g. \'daily\'). Omit for all cadences. (optional) (default to undefined)
let collector: 'desktop' | 'cloud'; //Only prompts AmICited Desktop checks (\'desktop\') or the cloud checks (\'cloud\'). Omit for both. On prompts-metrics it narrows the rows, not the header stats. (optional) (default to undefined)
let article: 'with' | 'without'; //Restrict the returned rows to the prompts that have already produced an article (\'with\') or have not produced one yet (\'without\'). Omit for both. Does not affect the header stats. (optional) (default to undefined)
let intent: string; //Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats. (optional) (default to undefined)
let promptId: Array<string>; //Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats. (optional) (default to undefined)

const { status, data } = await apiInstance.getPromptsMetrics(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    search,
    limit,
    offset,
    status,
    schedule,
    collector,
    article,
    intent,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|
| **search** | [**string**] | Case-insensitive substring match on the prompt text. Omit or empty for no text filter. Stacks with the other filters. | (optional) defaults to undefined|
| **limit** | [**number**] | How many prompt rows to return. Defaults to the whole set. | (optional) defaults to 500|
| **offset** | [**number**] | Row offset the page starts at. | (optional) defaults to 0|
| **status** | [**&#39;cited&#39; | &#39;missing&#39; | &#39;processing&#39; | &#39;failed&#39;**]**Array<&#39;cited&#39; &#124; &#39;missing&#39; &#124; &#39;processing&#39; &#124; &#39;failed&#39;>** | Restrict the returned rows to one citation outcome (\&#39;cited\&#39;, \&#39;missing\&#39;) or scrape-lifecycle state (\&#39;processing\&#39;, \&#39;failed\&#39;). Omit for all. Does not affect the header stats. | (optional) defaults to undefined|
| **schedule** | **AmICitedPromptSchedule** | Restrict the returned rows to one scan cadence (e.g. \&#39;daily\&#39;). Omit for all cadences. | (optional) defaults to undefined|
| **collector** | [**&#39;desktop&#39; | &#39;cloud&#39;**]**Array<&#39;desktop&#39; &#124; &#39;cloud&#39;>** | Only prompts AmICited Desktop checks (\&#39;desktop\&#39;) or the cloud checks (\&#39;cloud\&#39;). Omit for both. On prompts-metrics it narrows the rows, not the header stats. | (optional) defaults to undefined|
| **article** | [**&#39;with&#39; | &#39;without&#39;**]**Array<&#39;with&#39; &#124; &#39;without&#39;>** | Restrict the returned rows to the prompts that have already produced an article (\&#39;with\&#39;) or have not produced one yet (\&#39;without\&#39;). Omit for both. Does not affect the header stats. | (optional) defaults to undefined|
| **intent** | [**string**] | Restrict the returned rows to the prompts whose search intent is this one. A prompt nothing has labelled yet is excluded by any intent. Omit for every prompt. Does not affect the header stats. | (optional) defaults to undefined|
| **promptId** | **Array&lt;string&gt;** | Restrict the returned rows to these prompts (repeat the parameter for several). Omit for every prompt. Does not affect the header stats. | (optional) defaults to undefined|


### Return type

**AmICitedPromptsMetricsResponse**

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

# **getSetupStatus**
> AmICitedSetupStatusResponse getSetupStatus()

First-run \"account setup\" state for the workspace\'s AmICited section.  A cheap poll (one ES existence check + at most two PG counts) the frontend gate uses to show a setup animation for a first-time user until their very first AI response lands, then unlock the AmICited dashboard.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain to report on; omit before a domain exists (optional) (default to undefined)

const { status, data } = await apiInstance.getSetupStatus(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain to report on; omit before a domain exists | (optional) defaults to undefined|


### Return type

**AmICitedSetupStatusResponse**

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

# **getShoppingMetrics**
> AmICitedShoppingMetricsResponse getShoppingMetrics()

The Shopping report: the product cards ChatGPT and Google showed for the domain\'s tracked prompts, as headline counts against the previous window, cards per day by channel, and the most shown products and sellers.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)
let placement: ShoppingPlacement; //\'free\' for ChatGPT\'s product cards and Google\'s free listings, \'ads\' for Google Shopping ads. Omit for both. (optional) (default to undefined)

const { status, data } = await apiInstance.getShoppingMetrics(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    placement
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to report on | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|
| **placement** | **ShoppingPlacement** | \&#39;free\&#39; for ChatGPT\&#39;s product cards and Google\&#39;s free listings, \&#39;ads\&#39; for Google Shopping ads. Omit for both. | (optional) defaults to undefined|


### Return type

**AmICitedShoppingMetricsResponse**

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

# **getSourceDetail**
> AmICitedSourceDetailResponse getSourceDetail()

Drill-down for one cited host (the Sources drawer): its top cited pages and the individual AI responses that cited it, each resolved back to the prompt it answered.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the host was cited for (default to undefined)
let host: string; //Cited host (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)

const { status, data } = await apiInstance.getSourceDetail(
    workspaceId,
    domainId,
    host,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the host was cited for | defaults to undefined|
| **host** | [**string**] | Cited host | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|


### Return type

**AmICitedSourceDetailResponse**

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

# **getSourceGroups**
> AmICitedSourceGroupsResponse getSourceGroups()


### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict the rows to a single tracking country. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)
let segment: CitationSegment; //Narrow to one slice of the cited sources. (optional) (default to undefined)
let urlQuery: string; //Keep only cited URLs containing this text (case-insensitive). (optional) (default to undefined)
let groupBy: 'domain' | 'subreddit'; // (optional) (default to 'domain')
let limit: number; //How many groups to return. (optional) (default to 25)
let offset: number; //Row offset the page starts at. (optional) (default to 0)

const { status, data } = await apiInstance.getSourceGroups(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    segment,
    urlQuery,
    groupBy,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict the rows to a single tracking country. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|
| **segment** | **CitationSegment** | Narrow to one slice of the cited sources. | (optional) defaults to undefined|
| **urlQuery** | [**string**] | Keep only cited URLs containing this text (case-insensitive). | (optional) defaults to undefined|
| **groupBy** | [**&#39;domain&#39; | &#39;subreddit&#39;**]**Array<&#39;domain&#39; &#124; &#39;subreddit&#39;>** |  | (optional) defaults to 'domain'|
| **limit** | [**number**] | How many groups to return. | (optional) defaults to 25|
| **offset** | [**number**] | Row offset the page starts at. | (optional) defaults to 0|


### Return type

**AmICitedSourceGroupsResponse**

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

# **getSourceUrls**
> AmICitedSourceUrlsResponse getSourceUrls()

One page of the Sources page\'s cited-URL table, most cited first.  Takes the Sources filters, plus the three page labels, which narrow in the read so ``total`` counts every URL the table can reach. A page with no stored label on a narrowed axis is left out.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict the rows to a single tracking country. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)
let segment: CitationSegment; //Narrow to one slice of the cited sources. (optional) (default to undefined)
let urlQuery: string; //Keep only cited URLs containing this text (case-insensitive). (optional) (default to undefined)
let pageType: string; //Keep only pages with this page type. (optional) (default to undefined)
let contentFormat: string; //Keep only pages with this content format. (optional) (default to undefined)
let contentAngle: string; //Keep only pages with this content angle. (optional) (default to undefined)
let limit: number; //How many URL rows to return. (optional) (default to 50)
let offset: number; //Row offset the page starts at. (optional) (default to 0)

const { status, data } = await apiInstance.getSourceUrls(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    segment,
    urlQuery,
    pageType,
    contentFormat,
    contentAngle,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict the rows to a single tracking country. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|
| **segment** | **CitationSegment** | Narrow to one slice of the cited sources. | (optional) defaults to undefined|
| **urlQuery** | [**string**] | Keep only cited URLs containing this text (case-insensitive). | (optional) defaults to undefined|
| **pageType** | [**string**] | Keep only pages with this page type. | (optional) defaults to undefined|
| **contentFormat** | [**string**] | Keep only pages with this content format. | (optional) defaults to undefined|
| **contentAngle** | [**string**] | Keep only pages with this content angle. | (optional) defaults to undefined|
| **limit** | [**number**] | How many URL rows to return. | (optional) defaults to 50|
| **offset** | [**number**] | Row offset the page starts at. | (optional) defaults to 0|


### Return type

**AmICitedSourceUrlsResponse**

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

# **getSourcesMetrics**
> AmICitedSourcesMetricsResponse getSourcesMetrics()

Full metric payload for the Sources page — header counters, citations over time (by provider and by top domain), the source × provider citation matrix (domain + URL), and the ranked domain / URL tables. All computed from real ``amicited_sources`` data.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to summarise (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Any of 1–32 comma-separated provider slugs. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Any of 1–100 comma-separated tag UUIDs. (optional) (default to undefined)
let segment: CitationSegment; //Narrow every figure to one slice of the cited sources: \'offsite\' (every host but the tracked domain), a platform (\'youtube\', \'linkedin\', \'reddit\', \'facebook\', \'medium\', \'wikipedia\', \'x\'), or a source type (\'ugc\' for every platform, \'edu\', \'org\', \'other\'). Omit for all sources. (optional) (default to undefined)
let urlQuery: string; //Narrow every figure to cited URLs containing this text (case-insensitive). (optional) (default to undefined)

const { status, data } = await apiInstance.getSourcesMetrics(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    segment,
    urlQuery
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to summarise | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Any of 1–32 comma-separated provider slugs. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Any of 1–100 comma-separated tag UUIDs. | (optional) defaults to undefined|
| **segment** | **CitationSegment** | Narrow every figure to one slice of the cited sources: \&#39;offsite\&#39; (every host but the tracked domain), a platform (\&#39;youtube\&#39;, \&#39;linkedin\&#39;, \&#39;reddit\&#39;, \&#39;facebook\&#39;, \&#39;medium\&#39;, \&#39;wikipedia\&#39;, \&#39;x\&#39;), or a source type (\&#39;ugc\&#39; for every platform, \&#39;edu\&#39;, \&#39;org\&#39;, \&#39;other\&#39;). Omit for all sources. | (optional) defaults to undefined|
| **urlQuery** | [**string**] | Narrow every figure to cited URLs containing this text (case-insensitive). | (optional) defaults to undefined|


### Return type

**AmICitedSourcesMetricsResponse**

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

# **listPromptCitationReports**
> CitationReportListResponse listPromptCitationReports()

List previously generated Compare-any-URL reports for a prompt (#6431).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain (default to undefined)
let promptId: string; //Prompt the reports belong to (default to undefined)

const { status, data } = await apiInstance.listPromptCitationReports(
    workspaceId,
    domainId,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain | defaults to undefined|
| **promptId** | [**string**] | Prompt the reports belong to | defaults to undefined|


### Return type

**CitationReportListResponse**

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

# **regenerateDomainSemanticMap**
> SemanticMapRegenerateResponse regenerateDomainSemanticMap()

Force a domain-wide semantic-map rebuild (bypasses the daily throttle).

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to map (default to undefined)

const { status, data } = await apiInstance.regenerateDomainSemanticMap(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to map | defaults to undefined|


### Return type

**SemanticMapRegenerateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **regeneratePromptSemanticMap**
> SemanticMapRegenerateResponse regeneratePromptSemanticMap(semanticMapRegenerateRequest)

Enqueue semantic scatter-map regeneration for one prompt.

### Example

```typescript
import {
    AmICitedAnalyticsApi,
    Configuration,
    SemanticMapRegenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedAnalyticsApi(configuration);

let semanticMapRegenerateRequest: SemanticMapRegenerateRequest; //

const { status, data } = await apiInstance.regeneratePromptSemanticMap(
    semanticMapRegenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **semanticMapRegenerateRequest** | **SemanticMapRegenerateRequest**|  | |


### Return type

**SemanticMapRegenerateResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**202** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

