# AmICitedReportsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAuthority**](#getauthority) | **GET** /v2/amicited/reports/authority | Get Authority|
|[**getAuthorityCorrelation**](#getauthoritycorrelation) | **GET** /v2/amicited/reports/authority-correlation | Get Authority Correlation|
|[**getAuthorityPositions**](#getauthoritypositions) | **GET** /v2/amicited/reports/authority-correlation/positions | Get Authority Positions|
|[**getCannibalizationQueries**](#getcannibalizationqueries) | **GET** /v2/amicited/reports/cannibalization/queries | Get Cannibalization Queries|
|[**getCannibalizationQuery**](#getcannibalizationquery) | **GET** /v2/amicited/reports/cannibalization/query | Get Cannibalization Query|
|[**getCannibalizationTrend**](#getcannibalizationtrend) | **GET** /v2/amicited/reports/cannibalization/trend | Get Cannibalization Trend|
|[**getCompetitorSitemapStructure**](#getcompetitorsitemapstructure) | **GET** /v2/amicited/reports/competitor-sitemaps/structure | Get Competitor Sitemap Structure|
|[**getCompetitorSitemapVelocity**](#getcompetitorsitemapvelocity) | **GET** /v2/amicited/reports/competitor-sitemaps/velocity | Get Competitor Sitemap Velocity|
|[**getCompetitorSitemapVocabulary**](#getcompetitorsitemapvocabulary) | **GET** /v2/amicited/reports/competitor-sitemaps/vocabulary | Get Competitor Sitemap Vocabulary|
|[**getContentChangeKeywords**](#getcontentchangekeywords) | **GET** /v2/amicited/reports/content-changes/keywords | Get Content Change Keywords|
|[**getContentChanges**](#getcontentchanges) | **GET** /v2/amicited/reports/content-changes | Get Content Changes|
|[**getContentKeywordPagePairs**](#getcontentkeywordpagepairs) | **GET** /v2/amicited/reports/content-keyword-page-pairs | Get Content Keyword Page Pairs|
|[**getCtrGap**](#getctrgap) | **GET** /v2/amicited/reports/ctr-gap | Get Ctr Gap|
|[**getIndexBloat**](#getindexbloat) | **GET** /v2/amicited/reports/index-bloat | Get Index Bloat|
|[**getIndexBloatZeroImpressionsTimeline**](#getindexbloatzeroimpressionstimeline) | **GET** /v2/amicited/reports/index-bloat/zero-impressions-timeline | Get Index Bloat Zero Impressions Timeline|
|[**getIntentSeries**](#getintentseries) | **GET** /v2/amicited/reports/intent-series | Get Intent Series|
|[**getInverseGap**](#getinversegap) | **GET** /v2/amicited/reports/citation-gap/inverse | Get Inverse Gap|
|[**getInverseGapPrompts**](#getinversegapprompts) | **GET** /v2/amicited/reports/citation-gap/inverse/prompts | Get Inverse Gap Prompts|
|[**getInvisibleWinners**](#getinvisiblewinners) | **GET** /v2/amicited/reports/citation-gap/invisible-winners | Get Invisible Winners|
|[**getKeywordPagePairs**](#getkeywordpagepairs) | **GET** /v2/amicited/reports/keyword-page-pairs | Get Keyword Page Pairs|
|[**getNgrams**](#getngrams) | **GET** /v2/amicited/reports/ngrams | Get Ngrams|
|[**getOpportunitiesOverview**](#getopportunitiesoverview) | **GET** /v2/amicited/reports/opportunities-overview | Get Opportunities Overview|
|[**getPageFamilyHealth**](#getpagefamilyhealth) | **GET** /v2/amicited/reports/page-families/health | Get Page Family Health|
|[**getPageFamilyMarketRollup**](#getpagefamilymarketrollup) | **GET** /v2/amicited/reports/page-families/market-rollup | Get Page Family Market Rollup|
|[**getPageFamilyRelationTimeline**](#getpagefamilyrelationtimeline) | **GET** /v2/amicited/reports/page-families/timeline | Get Page Family Relation Timeline|
|[**getPageFamilyTraffic**](#getpagefamilytraffic) | **GET** /v2/amicited/reports/page-families/traffic | Get Page Family Traffic|
|[**getPageFamilyTranslationGaps**](#getpagefamilytranslationgaps) | **GET** /v2/amicited/reports/page-families/translation-gaps | Get Page Family Translation Gaps|
|[**getPaidGaps**](#getpaidgaps) | **GET** /v2/amicited/reports/paid-gaps | Get Paid Gaps|
|[**getPaidKeywordPagePairs**](#getpaidkeywordpagepairs) | **GET** /v2/amicited/reports/paid-keyword-page-pairs | Get Paid Keyword Page Pairs|
|[**getPositionMoverCauses**](#getpositionmovercauses) | **GET** /v2/amicited/reports/position-movers/causes | Get Position Mover Causes|
|[**getPositionMoverCounts**](#getpositionmovercounts) | **GET** /v2/amicited/reports/position-movers/counts | Get Position Mover Counts|
|[**getPositionMoverCrossing**](#getpositionmovercrossing) | **GET** /v2/amicited/reports/position-movers/segments/crossing | Get Position Mover Crossing|
|[**getPositionMoverDailyCounts**](#getpositionmoverdailycounts) | **GET** /v2/amicited/reports/position-movers/daily-counts | Get Position Mover Daily Counts|
|[**getPositionMoverSegments**](#getpositionmoversegments) | **GET** /v2/amicited/reports/position-movers/segments | Get Position Mover Segments|
|[**getPositionMovers**](#getpositionmovers) | **GET** /v2/amicited/reports/position-movers | Get Position Movers|
|[**getQuadrant**](#getquadrant) | **GET** /v2/amicited/reports/quadrant | Get Quadrant|
|[**getQueryCoverage**](#getquerycoverage) | **GET** /v2/amicited/reports/query-coverage | Get Query Coverage|
|[**getQueryCoverageSummary**](#getquerycoveragesummary) | **GET** /v2/amicited/reports/query-coverage/summary | Get Query Coverage Summary|
|[**getShareOfSearch**](#getshareofsearch) | **GET** /v2/amicited/reports/share-of-search | Get Share Of Search|
|[**getSiteOperators**](#getsiteoperators) | **GET** /v2/amicited/reports/site-operators | Get Site Operators|
|[**getStrikingDistance**](#getstrikingdistance) | **GET** /v2/amicited/reports/striking-distance | Get Striking Distance|
|[**getTrafficSeries**](#gettrafficseries) | **GET** /v2/amicited/reports/traffic-series | Get Traffic Series|
|[**getTrafficSources**](#gettrafficsources) | **GET** /v2/amicited/reports/traffic-sources | Get Traffic Sources|
|[**getUnifiedPages**](#getunifiedpages) | **GET** /v2/amicited/reports/pages | Get Unified Pages|

# **getAuthority**
> AmICitedAuthorityResponse getAuthority()

Return the backlink authority of the domain, its pages and its rivals.  One list rather than a route per kind, because the question is comparative: a score of 412 means nothing until the competitors tracked beside it are on the same page. A metric the vendor did not report stays null, and a row whose values were measured before the day it is filed under says so with ``carried_forward``, since snapshots are taken monthly rather than daily.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let scope: AuthorityScopeFilter; // (optional) (default to undefined)
let sortBy: AuthoritySort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getAuthority(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    scope,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **scope** | **AuthorityScopeFilter** |  | (optional) defaults to undefined|
| **sortBy** | **AuthoritySort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedAuthorityResponse**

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

# **getAuthorityCorrelation**
> AmICitedAuthorityCorrelationResponse getAuthorityCorrelation()

Return how backlink authority lines up with Google rank for this domain.  Every host that appeared on a Google SERP for this domain\'s prompts over the window, banded against the authority and the backlinks behind it, with a Spearman coefficient for each. The response always states its coverage: we measure tracked domains and named competitors rather than the web, so the charts rest on a subset and a reader has to be able to see how large it is.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let promptId: string; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)
let sortBy: 'authority_score' | 'backlinks' | 'referring_domains' | 'best_position' | 'appearances' | 'average_position' | 'weighted_position' | 'host'; // (optional) (default to 'authority_score')
let sortOrder: 'asc' | 'desc'; // (optional) (default to 'desc')

const { status, data } = await apiInstance.getAuthorityCorrelation(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    promptId,
    offset,
    limit,
    sortBy,
    sortOrder
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **promptId** | [**string**] |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **sortBy** | [**&#39;authority_score&#39; | &#39;backlinks&#39; | &#39;referring_domains&#39; | &#39;best_position&#39; | &#39;appearances&#39; | &#39;average_position&#39; | &#39;weighted_position&#39; | &#39;host&#39;**]**Array<&#39;authority_score&#39; &#124; &#39;backlinks&#39; &#124; &#39;referring_domains&#39; &#124; &#39;best_position&#39; &#124; &#39;appearances&#39; &#124; &#39;average_position&#39; &#124; &#39;weighted_position&#39; &#124; &#39;host&#39;>** |  | (optional) defaults to 'authority_score'|
| **sortOrder** | [**&#39;asc&#39; | &#39;desc&#39;**]**Array<&#39;asc&#39; &#124; &#39;desc&#39;>** |  | (optional) defaults to 'desc'|


### Return type

**AmICitedAuthorityCorrelationResponse**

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

# **getAuthorityPositions**
> AmICitedAuthorityPositionsResponse getAuthorityPositions()

Return the newest AI-citation positions against the cited host\'s authority.  Includes the existing newest-first capped citations, full-window position totals per host and engine, and the positioned citation count of the own domain and each tracked competitor per engine.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let promptId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAuthorityPositions(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **promptId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**AmICitedAuthorityPositionsResponse**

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

# **getCannibalizationQueries**
> CannibalizationQueriesResponse getCannibalizationQueries()

Return one page of queries ranked by more than one URL.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let platform: WarehousePlatform; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: CannibalizationSort; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCannibalizationQueries(
    startDate,
    endDate,
    workspaceId,
    domainId,
    platform,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    limit,
    offset,
    sort
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **WarehousePlatform** |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | **CannibalizationSort** |  | (optional) defaults to undefined|


### Return type

**CannibalizationQueriesResponse**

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

# **getCannibalizationQuery**
> CannibalizationDetailResponse getCannibalizationQuery()

Return every URL competing on one query, with its daily positions.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let platform: WarehousePlatform; // (default to undefined)
let query: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getCannibalizationQuery(
    startDate,
    endDate,
    workspaceId,
    domainId,
    platform,
    query,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **WarehousePlatform** |  | defaults to undefined|
| **query** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**CannibalizationDetailResponse**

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

# **getCannibalizationTrend**
> CannibalizationTrendResponse getCannibalizationTrend()

Return how many queries had more than one ranking URL on each day.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let platform: WarehousePlatform; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getCannibalizationTrend(
    startDate,
    endDate,
    workspaceId,
    domainId,
    platform,
    filter,
    comparisonStartDate,
    comparisonEndDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **platform** | **WarehousePlatform** |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**CannibalizationTrendResponse**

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

# **getCompetitorSitemapStructure**
> AmICitedCompetitorStructureResponse getCompetitorSitemapStructure()

Return structural summaries and competitor-only section gaps.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 100)
let depth: number; // (optional) (default to 1)

const { status, data } = await apiInstance.getCompetitorSitemapStructure(
    workspaceId,
    domainId,
    offset,
    limit,
    depth
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 100|
| **depth** | [**number**] |  | (optional) defaults to 1|


### Return type

**AmICitedCompetitorStructureResponse**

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

# **getCompetitorSitemapVelocity**
> AmICitedCompetitorVelocityResponse getCompetitorSitemapVelocity()

Return host and section publishing velocity over a preset or custom window.  ``start_date`` and ``end_date`` (ISO dates, both required, at most 3660 days) override the ``days`` preset.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 100)
let days: number; // (optional) (default to 30)
let startDate: string; //First day (UTC) of a custom range; needs end_date (optional) (default to undefined)
let endDate: string; //Last day (UTC) of a custom range of at most 3660 days; overrides days (optional) (default to undefined)
let depth: number; // (optional) (default to 1)
let includeRestamped: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getCompetitorSitemapVelocity(
    workspaceId,
    domainId,
    offset,
    limit,
    days,
    startDate,
    endDate,
    depth,
    includeRestamped
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 100|
| **days** | [**number**] |  | (optional) defaults to 30|
| **startDate** | [**string**] | First day (UTC) of a custom range; needs end_date | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day (UTC) of a custom range of at most 3660 days; overrides days | (optional) defaults to undefined|
| **depth** | [**number**] |  | (optional) defaults to 1|
| **includeRestamped** | [**boolean**] |  | (optional) defaults to false|


### Return type

**AmICitedCompetitorVelocityResponse**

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

# **getCompetitorSitemapVocabulary**
> AmICitedCompetitorVocabularyResponse getCompetitorSitemapVocabulary()

Return URL-path vocabulary shared by or missing from the customer\'s site.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 100)
let words: number; // (optional) (default to 2)
let onlyGaps: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getCompetitorSitemapVocabulary(
    workspaceId,
    domainId,
    offset,
    limit,
    words,
    onlyGaps
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 100|
| **words** | [**number**] |  | (optional) defaults to 2|
| **onlyGaps** | [**boolean**] |  | (optional) defaults to false|


### Return type

**AmICitedCompetitorVocabularyResponse**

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

# **getContentChangeKeywords**
> AmICitedContentChangeKeywordsResponse getContentChangeKeywords()

Return the queries one changed page was shown for either side of its change.  How many in each window, which were gained and lost, and how many per day. Its own read because counting keywords for every changed page costs a scan of the keyword mart the report could not afford on every load.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let page: string; // (default to undefined)
let changedOn: string; // (default to undefined)

const { status, data } = await apiInstance.getContentChangeKeywords(
    workspaceId,
    domainId,
    page,
    changedOn
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **page** | [**string**] |  | defaults to undefined|
| **changedOn** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedContentChangeKeywordsResponse**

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

# **getContentChanges**
> AmICitedContentChangesResponse getContentChanges()

Return whether the content work done in the window is earning traffic.  One row per URL we published or edited, dated by the day we observed the change rather than by what the CMS claims, with everything the page earned from that day onward. The scorecards lead with the hit rate: what share of the work old enough to judge earned anything at all. The cohort matrix shows each month\'s work month by month afterwards, in clicks, in average position and in how many of that month\'s pages were shown or earned a click. A rank that improves while clicks stay flat is a snippet problem, a rank that does not move is a content problem, and a click total carried by a handful of the month\'s pages is a third thing again.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let changeTypes: Array<ContentChangeType>; // (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let includeRestamped: boolean; // (optional) (default to false)
let sortBy: ContentChangeSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getContentChanges(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    platform,
    changeTypes,
    directory,
    includeRestamped,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **changeTypes** | **Array&lt;ContentChangeType&gt;** |  | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **includeRestamped** | [**boolean**] |  | (optional) defaults to false|
| **sortBy** | **ContentChangeSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedContentChangesResponse**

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

# **getContentKeywordPagePairs**
> AmICitedContentKeywordPagePairsResponse getContentKeywordPagePairs()

Return the phrases a domain\'s own pages use about themselves.  The wording each crawled page repeats in its ``h1``, ``h2``, ``h3`` and paragraphs, read as candidate keywords for that page. Feeds the link-rule import wizard\'s content tab, which is the only one that answers for a page with no search traffic -- and an orphan page usually has none. Needs a finished site audit for the domain; without one the request is refused with the reason rather than answered empty.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let pageFilter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let elements: Array<string>; // (optional) (default to undefined)
let words: number; // (optional) (default to 3)
let minOccurrences: number; // (optional) (default to 3)
let keywordContains: string; // (optional) (default to undefined)
let sortBy: ContentKeywordPagePairSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getContentKeywordPagePairs(
    startDate,
    endDate,
    workspaceId,
    domainId,
    pageFilter,
    comparisonStartDate,
    comparisonEndDate,
    elements,
    words,
    minOccurrences,
    keywordContains,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **pageFilter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **elements** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **words** | [**number**] |  | (optional) defaults to 3|
| **minOccurrences** | [**number**] |  | (optional) defaults to 3|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **ContentKeywordPagePairSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedContentKeywordPagePairsResponse**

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

# **getCtrGap**
> AmICitedCtrGapResponse getCtrGap()

Return the queries or pages earning less than this site\'s own CTR curve.  Rows in the requested position band whose measured click-through rate is materially below what this domain achieves at that rank, in that country, on that device — and, for pages, in that section. Ordered by the clicks the gap is costing rather than by the percentage-point difference. The response names the fit it measured against, and says plainly that SERP features can suppress a click-through rate independently of the listing\'s copy.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let altitude: CtrGapAltitude; // (optional) (default to undefined)
let positionMin: number; // (optional) (default to 1.0)
let positionMax: number; // (optional) (default to 10.0)
let minImpressions: number; // (optional) (default to 100)
let minGapRatio: number; // (optional) (default to 0.2)
let sortBy: CtrGapSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getCtrGap(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    altitude,
    positionMin,
    positionMax,
    minImpressions,
    minGapRatio,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **altitude** | **CtrGapAltitude** |  | (optional) defaults to undefined|
| **positionMin** | [**number**] |  | (optional) defaults to 1.0|
| **positionMax** | [**number**] |  | (optional) defaults to 10.0|
| **minImpressions** | [**number**] |  | (optional) defaults to 100|
| **minGapRatio** | [**number**] |  | (optional) defaults to 0.2|
| **sortBy** | **CtrGapSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedCtrGapResponse**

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

# **getIndexBloat**
> AmICitedIndexBloatResponse getIndexBloat()

Return the pages that are shown and earn nothing, or stopped being shown.  One row per URL per engine, in one of two states: shown in the window at or above the impression floor and at or below the click floor, or shown before the window and not inside it. Each row carries whatever index verdict the product already holds for that URL, and the response says how many rows have none yet, so a blank cell reads as \"not asked\" rather than \"not indexed\". Ordered by lifetime impressions, because the biggest wasted exposure is the best place to start.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let directory: string; // (optional) (default to '/')
let minImpressions: number; // (optional) (default to 100)
let maxClicks: number; // (optional) (default to 0)
let deepPosition: number; // (optional) (default to 20.0)
let lastImpressionBefore: string; // (optional) (default to undefined)
let refreshVerdicts: boolean; // (optional) (default to false)
let sortBy: IndexBloatSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getIndexBloat(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    directory,
    minImpressions,
    maxClicks,
    deepPosition,
    lastImpressionBefore,
    refreshVerdicts,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|
| **minImpressions** | [**number**] |  | (optional) defaults to 100|
| **maxClicks** | [**number**] |  | (optional) defaults to 0|
| **deepPosition** | [**number**] |  | (optional) defaults to 20.0|
| **lastImpressionBefore** | [**string**] |  | (optional) defaults to undefined|
| **refreshVerdicts** | [**boolean**] |  | (optional) defaults to false|
| **sortBy** | **IndexBloatSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedIndexBloatResponse**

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

# **getIndexBloatZeroImpressionsTimeline**
> AmICitedIndexBloatTimelineResponse getIndexBloatZeroImpressionsTimeline()

Return how many sitemap-listed URLs drew no impressions, per day.  One point per day per connected organic engine, over every URL the presence mart has ever seen shown for this domain that the sitemap ledger currently lists -- not the index-bloat candidate set, and not gated by its thresholds.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let directory: string; // (optional) (default to '/')

const { status, data } = await apiInstance.getIndexBloatZeroImpressionsTimeline(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    directory
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to '/'|


### Return type

**AmICitedIndexBloatTimelineResponse**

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

# **getIntentSeries**
> AmICitedIntentSeriesResponse getIntentSeries()

Return a window of ranked keywords, banded by search intent.  Nine bands, one per intent in the closed set plus `unlabelled` for a keyword the classification pass has not reached yet -- the two beside `KeywordRankBandsChart`\'s own `keywords` series on the unified keywords page.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)

const { status, data } = await apiInstance.getIntentSeries(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedIntentSeriesResponse**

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

# **getInverseGap**
> AmICitedInverseGapResponse getInverseGap()

Return our URLs the assistants cite that rank poorly or not at all.  The other direction of the same gap: answer quality is present and authority is not, which is a linking and promotion problem rather than a content one. A URL the warehouse has never seen keeps a null position — \"not ranking\" is the finding, and 0 would read as \"ranked first\".

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let minPosition: number; // (optional) (default to 20.0)
let minCitations: number; // (optional) (default to 1)
let sortBy: InverseGapSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getInverseGap(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    minPosition,
    minCitations,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **minPosition** | [**number**] |  | (optional) defaults to 20.0|
| **minCitations** | [**number**] |  | (optional) defaults to 1|
| **sortBy** | **InverseGapSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedInverseGapResponse**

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

# **getInverseGapPrompts**
> AmICitedInverseGapPromptsResponse getInverseGapPrompts()

Return tracked prompts whose AI answers cited one exact URL.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let url: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 25)

const { status, data } = await apiInstance.getInverseGapPrompts(
    startDate,
    endDate,
    workspaceId,
    domainId,
    url,
    comparisonStartDate,
    comparisonEndDate,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **url** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 25|


### Return type

**AmICitedInverseGapPromptsResponse**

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

# **getInvisibleWinners**
> AmICitedInvisibleWinnersResponse getInvisibleWinners()

Return queries we rank at the top of and the assistants never cite.  Every rate is a proportion over the runs behind it, with a Wilson interval, and a query whose prompts have not been run enough times arrives marked with a null rate rather than shown as zero. ``include_low_confidence=false`` withholds those. The response repeats the thresholds it selected on and carries the statement that rank and citation are near-independent signals.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let maxPosition: number; // (optional) (default to 10.0)
let minImpressions: number; // (optional) (default to 1)
let maxCitationRate: number; // (optional) (default to 0.2)
let includeLowConfidence: boolean; // (optional) (default to true)
let sortBy: InvisibleWinnerSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)
let intent: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getInvisibleWinners(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    maxPosition,
    minImpressions,
    maxCitationRate,
    includeLowConfidence,
    sortBy,
    sortOrder,
    offset,
    limit,
    intent
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **maxPosition** | [**number**] |  | (optional) defaults to 10.0|
| **minImpressions** | [**number**] |  | (optional) defaults to 1|
| **maxCitationRate** | [**number**] |  | (optional) defaults to 0.2|
| **includeLowConfidence** | [**boolean**] |  | (optional) defaults to true|
| **sortBy** | **InvisibleWinnerSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **intent** | [**string**] |  | (optional) defaults to undefined|


### Return type

**AmICitedInvisibleWinnersResponse**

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

# **getKeywordPagePairs**
> AmICitedKeywordPagePairsResponse getKeywordPagePairs()

Return one page of (keyword, page) pairs the domain already ranks for.  Which pages already rank for which searches, aggregated across country, device and every connected engine. Feeds the link-rule import dialog: the reader filters and sorts this list, then hands the rows it picks to the existing bulk-create path.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let pageFilter: Array<string>; // (optional) (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let sortBy: KeywordPagePairSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getKeywordPagePairs(
    startDate,
    endDate,
    workspaceId,
    domainId,
    pageFilter,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **pageFilter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **sortBy** | **KeywordPagePairSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedKeywordPagePairsResponse**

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

# **getNgrams**
> AmICitedNGramsResponse getNgrams()

Return the wording that recurs across one channel\'s search terms.  One response shape for both channels — organic queries and paid search terms — because the phrase counting is the same question on either side of search. The counts describe the top ``max_terms`` terms by impressions, and ``truncated`` says when that cap cut the input.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let channel: NGramChannel; // (optional) (default to undefined)
let size: number; // (optional) (default to 3)
let limit: number; // (optional) (default to 500)
let graphWords: number; // (optional) (default to 40)

const { status, data } = await apiInstance.getNgrams(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    channel,
    size,
    limit,
    graphWords
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **channel** | **NGramChannel** |  | (optional) defaults to undefined|
| **size** | [**number**] |  | (optional) defaults to 3|
| **limit** | [**number**] |  | (optional) defaults to 500|
| **graphWords** | [**number**] |  | (optional) defaults to 40|


### Return type

**AmICitedNGramsResponse**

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

# **getOpportunitiesOverview**
> AmICitedOpportunitiesResponse getOpportunitiesOverview()

What to fix first, from at most twenty rows per opportunity source.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)

const { status, data } = await apiInstance.getOpportunitiesOverview(
    workspaceId,
    domainId,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedOpportunitiesResponse**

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

# **getPageFamilyHealth**
> PageFamilyHealthResponse getPageFamilyHealth()

Return one page of every hreflang/canonical anomaly, per check.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainIds: Array<string>; //Repeat to filter to families touching any of these domains; omit for the whole workspace (optional) (default to undefined)
let startDate: string; //First day of the window (optional) (default to undefined)
let endDate: string; //Last day of the window, inclusive (optional) (default to undefined)
let search: string; //Match against any URL involved (optional) (default to undefined)
let descending: boolean; //Order every check by URL, Z to A (optional) (default to false)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getPageFamilyHealth(
    workspaceId,
    domainIds,
    startDate,
    endDate,
    search,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainIds** | **Array&lt;string&gt;** | Repeat to filter to families touching any of these domains; omit for the whole workspace | (optional) defaults to undefined|
| **startDate** | [**string**] | First day of the window | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | (optional) defaults to undefined|
| **search** | [**string**] | Match against any URL involved | (optional) defaults to undefined|
| **descending** | [**boolean**] | Order every check by URL, Z to A | (optional) defaults to false|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**PageFamilyHealthResponse**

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

# **getPageFamilyMarketRollup**
> MarketRollupResponse getPageFamilyMarketRollup()

Return traffic by hreflang language across the workspace.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainIds: Array<string>; //Repeat to filter to families touching any of these domains; omit for the whole workspace (optional) (default to undefined)
let startDate: string; //First day of the window (optional) (default to undefined)
let endDate: string; //Last day of the window, inclusive (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let search: string; //Match against the language (optional) (default to undefined)
let language: string; //Keep only rows in this hreflang language (optional) (default to undefined)
let minImpressions: number; //Keep only rows at or above this many organic impressions (optional) (default to undefined)
let sortBy: string; // (optional) (default to 'organic_clicks')
let descending: boolean; // (optional) (default to true)

const { status, data } = await apiInstance.getPageFamilyMarketRollup(
    workspaceId,
    domainIds,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    search,
    language,
    minImpressions,
    sortBy,
    descending
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainIds** | **Array&lt;string&gt;** | Repeat to filter to families touching any of these domains; omit for the whole workspace | (optional) defaults to undefined|
| **startDate** | [**string**] | First day of the window | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **search** | [**string**] | Match against the language | (optional) defaults to undefined|
| **language** | [**string**] | Keep only rows in this hreflang language | (optional) defaults to undefined|
| **minImpressions** | [**number**] | Keep only rows at or above this many organic impressions | (optional) defaults to undefined|
| **sortBy** | [**string**] |  | (optional) defaults to 'organic_clicks'|
| **descending** | [**boolean**] |  | (optional) defaults to true|


### Return type

**MarketRollupResponse**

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

# **getPageFamilyRelationTimeline**
> RelationTimelineResponse getPageFamilyRelationTimeline()

Return one page of the workspace\'s edges, with their change dates.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainIds: Array<string>; //Repeat to filter to families touching any of these domains; omit for the whole workspace (optional) (default to undefined)
let search: string; //Match against the source or target URL (optional) (default to undefined)
let relation: string; //Keep only canonical or only alternate declarations (optional) (default to undefined)
let hreflang: string; //Keep only declarations carrying this hreflang (optional) (default to undefined)
let source: string; //Where the run read it: html, sitemap or http (optional) (default to undefined)
let sortBy: string; // (optional) (default to 'changed_on')
let descending: boolean; // (optional) (default to true)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getPageFamilyRelationTimeline(
    workspaceId,
    domainIds,
    search,
    relation,
    hreflang,
    source,
    sortBy,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainIds** | **Array&lt;string&gt;** | Repeat to filter to families touching any of these domains; omit for the whole workspace | (optional) defaults to undefined|
| **search** | [**string**] | Match against the source or target URL | (optional) defaults to undefined|
| **relation** | [**string**] | Keep only canonical or only alternate declarations | (optional) defaults to undefined|
| **hreflang** | [**string**] | Keep only declarations carrying this hreflang | (optional) defaults to undefined|
| **source** | [**string**] | Where the run read it: html, sitemap or http | (optional) defaults to undefined|
| **sortBy** | [**string**] |  | (optional) defaults to 'changed_on'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**RelationTimelineResponse**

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

# **getPageFamilyTraffic**
> PageFamilyTrafficResponse getPageFamilyTraffic()

Return one page of the workspace\'s families, with their summed traffic.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainIds: Array<string>; //Repeat to filter to families touching any of these domains; omit for the whole workspace (optional) (default to undefined)
let startDate: string; //First day of the window (optional) (default to undefined)
let endDate: string; //Last day of the window, inclusive (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let search: string; //Match against any member URL (optional) (default to undefined)
let urls: Array<string>; //Keep only families with a member at one of these exact URLs (optional) (default to undefined)
let language: string; //Keep only rows in this hreflang language (optional) (default to undefined)
let minImpressions: number; //Keep only rows at or above this many organic impressions (optional) (default to undefined)
let minMembers: number; //Keep only families with at least this many members (optional) (default to undefined)
let sortBy: string; // (optional) (default to 'organic_clicks')
let descending: boolean; // (optional) (default to true)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getPageFamilyTraffic(
    workspaceId,
    domainIds,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    search,
    urls,
    language,
    minImpressions,
    minMembers,
    sortBy,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainIds** | **Array&lt;string&gt;** | Repeat to filter to families touching any of these domains; omit for the whole workspace | (optional) defaults to undefined|
| **startDate** | [**string**] | First day of the window | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **search** | [**string**] | Match against any member URL | (optional) defaults to undefined|
| **urls** | **Array&lt;string&gt;** | Keep only families with a member at one of these exact URLs | (optional) defaults to undefined|
| **language** | [**string**] | Keep only rows in this hreflang language | (optional) defaults to undefined|
| **minImpressions** | [**number**] | Keep only rows at or above this many organic impressions | (optional) defaults to undefined|
| **minMembers** | [**number**] | Keep only families with at least this many members | (optional) defaults to undefined|
| **sortBy** | [**string**] |  | (optional) defaults to 'organic_clicks'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**PageFamilyTrafficResponse**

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

# **getPageFamilyTranslationGaps**
> TranslationGapsResponse getPageFamilyTranslationGaps()

Return one page of families missing a language most others carry.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainIds: Array<string>; //Repeat to filter to families touching any of these domains; omit for the whole workspace (optional) (default to undefined)
let startDate: string; //First day of the window (optional) (default to undefined)
let endDate: string; //Last day of the window, inclusive (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let search: string; //Match against the head URL (optional) (default to undefined)
let missingLanguage: string; //Keep only families missing this language (optional) (default to undefined)
let minHeadClicks: number; //Keep only families whose head earns at least this many (optional) (default to undefined)
let sortBy: string; // (optional) (default to 'head_organic_clicks')
let descending: boolean; // (optional) (default to true)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getPageFamilyTranslationGaps(
    workspaceId,
    domainIds,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    search,
    missingLanguage,
    minHeadClicks,
    sortBy,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainIds** | **Array&lt;string&gt;** | Repeat to filter to families touching any of these domains; omit for the whole workspace | (optional) defaults to undefined|
| **startDate** | [**string**] | First day of the window | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **search** | [**string**] | Match against the head URL | (optional) defaults to undefined|
| **missingLanguage** | [**string**] | Keep only families missing this language | (optional) defaults to undefined|
| **minHeadClicks** | [**number**] | Keep only families whose head earns at least this many | (optional) defaults to undefined|
| **sortBy** | [**string**] |  | (optional) defaults to 'head_organic_clicks'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**TranslationGapsResponse**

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

# **getPaidGaps**
> AmICitedPaidGapsResponse getPaidGaps()

Return one page of search terms we pay for and have never ranked for.  Paid search terms with impressions in the window whose normalized keyword has never had an organic impression on any connected engine — a claim over all available organic history, not over the window. Ordered by cumulative historic spend, because the case for writing the page is the whole bill.  The response carries what the list cannot see: both networks withhold a large share of search terms, so `coverage` states the share of paid spend no visible term accounts for.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let minImpressions: number; // (optional) (default to 100)
let minCostMicros: number; // (optional) (default to 0)
let includeBrand: boolean; // (optional) (default to false)
let includeClosestPage: boolean; // (optional) (default to false)
let search: string; // (optional) (default to undefined)
let intent: string; // (optional) (default to undefined)
let sortBy: PaidGapsSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getPaidGaps(
    startDate,
    endDate,
    workspaceId,
    domainId,
    comparisonStartDate,
    comparisonEndDate,
    minImpressions,
    minCostMicros,
    includeBrand,
    includeClosestPage,
    search,
    intent,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **minImpressions** | [**number**] |  | (optional) defaults to 100|
| **minCostMicros** | [**number**] |  | (optional) defaults to 0|
| **includeBrand** | [**boolean**] |  | (optional) defaults to false|
| **includeClosestPage** | [**boolean**] |  | (optional) defaults to false|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **intent** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **PaidGapsSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedPaidGapsResponse**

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

# **getPaidKeywordPagePairs**
> AmICitedPaidKeywordPagePairsResponse getPaidKeywordPagePairs()

Return one page of (keyword, page) pairs the domain already pays for.  Which pages already receive paid clicks for which keywords, resolved from a keyword\'s own declared final URL when Google Ads reports one, or from the ad group\'s landing-page spend otherwise. Feeds the link-rule import dialog\'s paid tab, the same way the organic report feeds its organic one.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let pageFilter: Array<string>; // (optional) (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let sortBy: PaidKeywordPagePairSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getPaidKeywordPagePairs(
    startDate,
    endDate,
    workspaceId,
    domainId,
    pageFilter,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **pageFilter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **sortBy** | **PaidKeywordPagePairSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedPaidKeywordPagePairsResponse**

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

# **getPositionMoverCauses**
> PositionMoverCausesResponse getPositionMoverCauses()

Return possible causes for the rows of the same movers read.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; // (default to undefined)
let comparisonEndDate: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)
let countryLimit: number; // (optional) (default to 10)
let filterAxis: PositionMoverSegmentAxis; // (optional) (default to undefined)
let filterValue: string; // (optional) (default to undefined)
let reason: MoveReason; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 5000)
let includeKeywordPages: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getPositionMoverCauses(
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    workspaceId,
    domainId,
    grain,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains,
    countryLimit,
    filterAxis,
    filterValue,
    reason,
    offset,
    limit,
    includeKeywordPages
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | defaults to undefined|
| **comparisonEndDate** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|
| **countryLimit** | [**number**] |  | (optional) defaults to 10|
| **filterAxis** | **PositionMoverSegmentAxis** |  | (optional) defaults to undefined|
| **filterValue** | [**string**] |  | (optional) defaults to undefined|
| **reason** | **MoveReason** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 5000|
| **includeKeywordPages** | [**boolean**] |  | (optional) defaults to false|


### Return type

**PositionMoverCausesResponse**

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

# **getPositionMoverCounts**
> PositionMoversCountsResponse getPositionMoverCounts()

Return thresholded mover counts at the requested entity grain.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; // (default to undefined)
let comparisonEndDate: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getPositionMoverCounts(
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    workspaceId,
    domainId,
    grain,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | defaults to undefined|
| **comparisonEndDate** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|


### Return type

**PositionMoversCountsResponse**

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

# **getPositionMoverCrossing**
> PositionMoverCrossingResponse getPositionMoverCrossing()

Return a two-axis mover cross-tab at the requested entity grain.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; // (default to undefined)
let comparisonEndDate: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let axis: PositionMoverSegmentAxis; // (default to undefined)
let columnAxis: PositionMoverSegmentAxis; // (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)
let countryLimit: number; // (optional) (default to 10)
let filterAxis: PositionMoverSegmentAxis; // (optional) (default to undefined)
let filterValue: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getPositionMoverCrossing(
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    workspaceId,
    domainId,
    grain,
    axis,
    columnAxis,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains,
    countryLimit,
    filterAxis,
    filterValue
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | defaults to undefined|
| **comparisonEndDate** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **axis** | **PositionMoverSegmentAxis** |  | defaults to undefined|
| **columnAxis** | **PositionMoverSegmentAxis** |  | defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|
| **countryLimit** | [**number**] |  | (optional) defaults to 10|
| **filterAxis** | **PositionMoverSegmentAxis** |  | (optional) defaults to undefined|
| **filterValue** | [**string**] |  | (optional) defaults to undefined|


### Return type

**PositionMoverCrossingResponse**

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

# **getPositionMoverDailyCounts**
> PositionMoverDailyCountsResponse getPositionMoverDailyCounts()

Return day-over-day gained and lost counts at the requested grain.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getPositionMoverDailyCounts(
    startDate,
    endDate,
    workspaceId,
    domainId,
    grain,
    comparisonStartDate,
    comparisonEndDate,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|


### Return type

**PositionMoverDailyCountsResponse**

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

# **getPositionMoverSegments**
> PositionMoverSegmentsResponse getPositionMoverSegments()

Return one-axis mover aggregates at the requested entity grain.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; // (default to undefined)
let comparisonEndDate: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let axis: PositionMoverSegmentAxis; // (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)
let countryLimit: number; // (optional) (default to 10)
let filterAxis: PositionMoverSegmentAxis; // (optional) (default to undefined)
let filterValue: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getPositionMoverSegments(
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    workspaceId,
    domainId,
    grain,
    axis,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains,
    countryLimit,
    filterAxis,
    filterValue
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | defaults to undefined|
| **comparisonEndDate** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **axis** | **PositionMoverSegmentAxis** |  | defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|
| **countryLimit** | [**number**] |  | (optional) defaults to 10|
| **filterAxis** | **PositionMoverSegmentAxis** |  | (optional) defaults to undefined|
| **filterValue** | [**string**] |  | (optional) defaults to undefined|


### Return type

**PositionMoverSegmentsResponse**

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

# **getPositionMovers**
> PositionMoversResponse getPositionMovers()

Return organic position changes at the requested entity grain.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let comparisonStartDate: string; // (default to undefined)
let comparisonEndDate: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let grain: PositionMoverGrain; // (default to undefined)
let platform: 'gsc' | 'bing_wmt'; // (optional) (default to undefined)
let outcome: 'improved' | 'lost'; // (optional) (default to undefined)
let positionThreshold: number; // (optional) (default to 1.0)
let clickThreshold: number; // (optional) (default to 0.0)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let keywordContains: string; // (optional) (default to undefined)
let urlContains: string; // (optional) (default to undefined)
let countryLimit: number; // (optional) (default to 10)
let filterAxis: PositionMoverSegmentAxis; // (optional) (default to undefined)
let filterValue: string; // (optional) (default to undefined)
let reason: MoveReason; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 5000)

const { status, data } = await apiInstance.getPositionMovers(
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    workspaceId,
    domainId,
    grain,
    platform,
    outcome,
    positionThreshold,
    clickThreshold,
    pageType,
    contentFormat,
    contentAngle,
    keywordContains,
    urlContains,
    countryLimit,
    filterAxis,
    filterValue,
    reason,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | defaults to undefined|
| **comparisonEndDate** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **grain** | **PositionMoverGrain** |  | defaults to undefined|
| **platform** | [**&#39;gsc&#39; | &#39;bing_wmt&#39;**]**Array<&#39;gsc&#39; &#124; &#39;bing_wmt&#39;>** |  | (optional) defaults to undefined|
| **outcome** | [**&#39;improved&#39; | &#39;lost&#39;**]**Array<&#39;improved&#39; &#124; &#39;lost&#39;>** |  | (optional) defaults to undefined|
| **positionThreshold** | [**number**] |  | (optional) defaults to 1.0|
| **clickThreshold** | [**number**] |  | (optional) defaults to 0.0|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **keywordContains** | [**string**] |  | (optional) defaults to undefined|
| **urlContains** | [**string**] |  | (optional) defaults to undefined|
| **countryLimit** | [**number**] |  | (optional) defaults to 10|
| **filterAxis** | **PositionMoverSegmentAxis** |  | (optional) defaults to undefined|
| **filterValue** | [**string**] |  | (optional) defaults to undefined|
| **reason** | **MoveReason** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 5000|


### Return type

**PositionMoversResponse**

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

# **getQuadrant**
> AmICitedQuadrantResponse getQuadrant()

Return one altitude\'s opportunity quadrant: demand against visibility.  One response shape for every altitude — keyword and page today, cluster with #7667 — because the four boxes mean the same thing at each. The split defaults to the medians of the returned set and is suppressed entirely below ``min_points_for_split``, where a median is one row away from moving.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let scope: QuadrantScope; // (optional) (default to undefined)
let visibilityAxis: QuadrantVisibilityAxis; // (optional) (default to undefined)
let demandSplit: number; // (optional) (default to undefined)
let visibilitySplit: number; // (optional) (default to undefined)
let limit: number; // (optional) (default to 500)

const { status, data } = await apiInstance.getQuadrant(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    scope,
    visibilityAxis,
    demandSplit,
    visibilitySplit,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **scope** | **QuadrantScope** |  | (optional) defaults to undefined|
| **visibilityAxis** | **QuadrantVisibilityAxis** |  | (optional) defaults to undefined|
| **demandSplit** | [**number**] |  | (optional) defaults to undefined|
| **visibilitySplit** | [**number**] |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 500|


### Return type

**AmICitedQuadrantResponse**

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

# **getQueryCoverage**
> AmICitedQueryCoverageResponse getQueryCoverage()

Return each page\'s real clicks and the share a query can be named for.  Search Console drops a row entirely when too few people searched its query, so every query-level report describes only part of a site\'s traffic. This lists the pages by how little of theirs can be named, blindest first, with the window\'s per-engine totals beside them. A window that predates the site pass reports its coverage as unknown rather than as complete.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let directory: string; // (optional) (default to undefined)
let sortBy: QueryCoverageSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getQueryCoverage(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    directory,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **directory** | [**string**] |  | (optional) defaults to undefined|
| **sortBy** | **QueryCoverageSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedQueryCoverageResponse**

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

# **getQueryCoverageSummary**
> AmICitedQueryCoverageSummaryResponse getQueryCoverageSummary()

Return the window\'s coverage ratios per engine, and nothing else.  What a report header needs to state one sentence beside a query list, so rendering the caveat does not pay for the page table underneath it.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)

const { status, data } = await apiInstance.getQueryCoverageSummary(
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
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|


### Return type

**AmICitedQueryCoverageSummaryResponse**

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

# **getShareOfSearch**
> AmICitedShareOfSearchResponse getShareOfSearch()

Return daily paid and organic traffic series for connected platforms.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)

const { status, data } = await apiInstance.getShareOfSearch(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|


### Return type

**AmICitedShareOfSearchResponse**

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

# **getSiteOperators**
> AmICitedSiteOperatorsResponse getSiteOperators()

Return the domains this domain\'s ``site:`` searches name.  Both polarities in one list: ``include`` for a search scoped to a domain, ``exclude`` for one that suppressed it. ``truncated`` says when the read\'s own cap cut the searches the counts were computed from.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let limit: number; // (optional) (default to 500)

const { status, data } = await apiInstance.getSiteOperators(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 500|


### Return type

**AmICitedSiteOperatorsResponse**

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

# **getStrikingDistance**
> AmICitedStrikingDistanceResponse getStrikingDistance()

Return one page of pages that own queries sitting in striking distance.  Queries in the requested position band with meaningful impressions, grouped by the page they were reported against, ordered by what a single piece of work on that page would return. Read at the keyword-and-page grain only — the response says so — because no other aggregation says which page owns a query.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let positionMin: number; // (optional) (default to 4.0)
let positionMax: number; // (optional) (default to 15.0)
let minImpressions: number; // (optional) (default to 100)
let targetPosition: number; // (optional) (default to 3.0)
let sortBy: StrikingDistanceSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getStrikingDistance(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    positionMin,
    positionMax,
    minImpressions,
    targetPosition,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **positionMin** | [**number**] |  | (optional) defaults to 4.0|
| **positionMax** | [**number**] |  | (optional) defaults to 15.0|
| **minImpressions** | [**number**] |  | (optional) defaults to 100|
| **targetPosition** | [**number**] |  | (optional) defaults to 3.0|
| **sortBy** | **StrikingDistanceSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedStrikingDistanceResponse**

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

# **getTrafficSeries**
> AmICitedTrafficSeriesResponse getTrafficSeries()

Return a window of daily organic and paid search traffic.  Domain reads sum every keyword; narrower annotation scopes aggregate only matching pages. Either side is empty when its platform is not connected -- an absence, never a window of zeroes.  Stacked `filter=field:op:value` conditions narrow the marts that carry the column, so a chart drawn above a filtered table answers the same question it does. Which fields are legal, and why the metrics are not among them, is `AmICitedTrafficSeriesQuery`.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let scopeType: AnnotationScopeType; // (optional) (default to undefined)
let scopeValue: string; // (optional) (default to undefined)
let scopeValues: Array<string>; //Several page URLs read in one call, each answered separately in `scopes`. Needs `scope_type=url` and no `scope_value`. (optional) (default to undefined)

const { status, data } = await apiInstance.getTrafficSeries(
    workspaceId,
    domainId,
    startDate,
    endDate,
    filter,
    scopeType,
    scopeValue,
    scopeValues
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **scopeType** | **AnnotationScopeType** |  | (optional) defaults to undefined|
| **scopeValue** | [**string**] |  | (optional) defaults to undefined|
| **scopeValues** | **Array&lt;string&gt;** | Several page URLs read in one call, each answered separately in &#x60;scopes&#x60;. Needs &#x60;scope_type&#x3D;url&#x60; and no &#x60;scope_value&#x60;. | (optional) defaults to undefined|


### Return type

**AmICitedTrafficSeriesResponse**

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

# **getTrafficSources**
> AmICitedTrafficSourcesResponse getTrafficSources()

Return the daily clicks and impressions each source sent.  One series per source that reported anything: each Search Console surface, Bing Webmaster Tools, and every connected ad platform. A source with no rows is absent rather than drawn at zero, because the two mean different things and only one of them is about traffic.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let country: string; // (optional) (default to undefined)
let device: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getTrafficSources(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    country,
    device
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **country** | [**string**] |  | (optional) defaults to undefined|
| **device** | [**string**] |  | (optional) defaults to undefined|


### Return type

**AmICitedTrafficSourcesResponse**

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

# **getUnifiedPages**
> AmICitedUnifiedPagesResponse getUnifiedPages()

Return one page of cross-channel organic and paid landing-page metrics.

### Example

```typescript
import {
    AmICitedReportsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedReportsApi(configuration);

let startDate: string; //First day of the window (default to undefined)
let endDate: string; //Last day of the window, inclusive (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let comparisonStartDate: string; //First day of the comparison window (optional) (default to undefined)
let comparisonEndDate: string; //Last day of the comparison window, inclusive (optional) (default to undefined)
let sortBy: 'page' | 'organic_clicks' | 'organic_impressions' | 'paid_clicks' | 'paid_impressions' | 'cost_micros' | 'conversions'; // (optional) (default to 'organic_clicks')
let sortOrder: AppDomainAmicitedKeywordWarehouseModelsSortOrder; // (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 50)

const { status, data } = await apiInstance.getUnifiedPages(
    startDate,
    endDate,
    workspaceId,
    domainId,
    filter,
    comparisonStartDate,
    comparisonEndDate,
    sortBy,
    sortOrder,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **startDate** | [**string**] | First day of the window | defaults to undefined|
| **endDate** | [**string**] | Last day of the window, inclusive | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **comparisonStartDate** | [**string**] | First day of the comparison window | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] | Last day of the comparison window, inclusive | (optional) defaults to undefined|
| **sortBy** | [**&#39;page&#39; | &#39;organic_clicks&#39; | &#39;organic_impressions&#39; | &#39;paid_clicks&#39; | &#39;paid_impressions&#39; | &#39;cost_micros&#39; | &#39;conversions&#39;**]**Array<&#39;page&#39; &#124; &#39;organic_clicks&#39; &#124; &#39;organic_impressions&#39; &#124; &#39;paid_clicks&#39; &#124; &#39;paid_impressions&#39; &#124; &#39;cost_micros&#39; &#124; &#39;conversions&#39;>** |  | (optional) defaults to 'organic_clicks'|
| **sortOrder** | **AppDomainAmicitedKeywordWarehouseModelsSortOrder** |  | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 50|


### Return type

**AmICitedUnifiedPagesResponse**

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

