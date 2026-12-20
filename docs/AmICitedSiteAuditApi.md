# AmICitedSiteAuditApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**confirmSiteAudit**](#confirmsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs | Confirm Site Audit|
|[**createLighthouseReport**](#createlighthousereport) | **POST** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | Create Lighthouse Report|
|[**createSiteAuditSitemapDiscovery**](#createsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries | Create Site Audit Sitemap Discovery|
|[**exportSiteAuditRuleLinks**](#exportsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links/export | Export Site Audit Rule Links|
|[**exportSiteAuditSignalPages**](#exportsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages/export | Export Site Audit Signal Pages|
|[**getLighthouseReport**](#getlighthousereport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports/{report_id} | Get Lighthouse Report|
|[**getSiteAuditAnchorAlignment**](#getsiteauditanchoralignment) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-alignment | Get Site Audit Anchor Alignment|
|[**getSiteAuditAnchorTexts**](#getsiteauditanchortexts) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-texts | Get Site Audit Anchor Texts|
|[**getSiteAuditInternalLinks**](#getsiteauditinternallinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/internal-links | Get Site Audit Internal Links|
|[**getSiteAuditLiveResults**](#getsiteauditliveresults) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/live | Get Site Audit Live Results|
|[**getSiteAuditOverview**](#getsiteauditoverview) | **GET** /v2/amicited/domains/{domain_id}/site-audit/overview | Get Site Audit Overview|
|[**getSiteAuditResponseTimes**](#getsiteauditresponsetimes) | **GET** /v2/amicited/domains/{domain_id}/site-audit/response-times | Get Site Audit Response Times|
|[**getSiteAuditRuleLinkDrift**](#getsiteauditrulelinkdrift) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-link-drift | Get Site Audit Rule Link Drift|
|[**getSiteAuditRun**](#getsiteauditrun) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id} | Get Site Audit Run|
|[**getSiteAuditSignalCorrelations**](#getsiteauditsignalcorrelations) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-correlations | Get Site Audit Signal Correlations|
|[**getSiteAuditSignalPages**](#getsiteauditsignalpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/signal-pages | Get Site Audit Signal Pages|
|[**getSiteAuditSitemapDiscovery**](#getsiteauditsitemapdiscovery) | **GET** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id} | Get Site Audit Sitemap Discovery|
|[**getSiteAuditVocabulary**](#getsiteauditvocabulary) | **GET** /v2/amicited/domains/{domain_id}/site-audit/vocabulary | Get Site Audit Vocabulary|
|[**listLighthouseReports**](#listlighthousereports) | **GET** /v2/amicited/domains/{domain_id}/site-audit/lighthouse-reports | List Lighthouse Reports|
|[**listSiteAuditIssues**](#listsiteauditissues) | **GET** /v2/amicited/domains/{domain_id}/site-audit/issues | List Site Audit Issues|
|[**listSiteAuditOutboundDomains**](#listsiteauditoutbounddomains) | **GET** /v2/amicited/domains/{domain_id}/site-audit/outbound-domains | List Site Audit Outbound Domains|
|[**listSiteAuditPageLinks**](#listsiteauditpagelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/links | List Site Audit Page Links|
|[**listSiteAuditPages**](#listsiteauditpages) | **GET** /v2/amicited/domains/{domain_id}/site-audit/pages | List Site Audit Pages|
|[**listSiteAuditRuleLinks**](#listsiteauditrulelinks) | **GET** /v2/amicited/domains/{domain_id}/site-audit/rule-links | List Site Audit Rule Links|
|[**listSiteAuditRuns**](#listsiteauditruns) | **GET** /v2/amicited/domains/{domain_id}/site-audit/runs | List Site Audit Runs|
|[**quoteSiteAudit**](#quotesiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/quotes | Quote Site Audit|
|[**readSiteAuditSitemapDiscovery**](#readsiteauditsitemapdiscovery) | **POST** /v2/amicited/domains/{domain_id}/site-audit/sitemap-discoveries/{discovery_id}/read | Read Site Audit Sitemap Discovery|
|[**runSiteAuditNow**](#runsiteauditnow) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/run-now | Run Site Audit Now|
|[**stopSiteAudit**](#stopsiteaudit) | **POST** /v2/amicited/domains/{domain_id}/site-audit/runs/{run_id}/stop | Stop Site Audit|

# **confirmSiteAudit**
> SiteAuditRunSchema confirmSiteAudit(siteAuditConfirmRequest)

Confirm a priced scan and place it in the schedule.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration,
    SiteAuditConfirmRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let siteAuditConfirmRequest: SiteAuditConfirmRequest; //

const { status, data } = await apiInstance.confirmSiteAudit(
    domainId,
    workspaceId,
    siteAuditConfirmRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **siteAuditConfirmRequest** | **SiteAuditConfirmRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditRunSchema**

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

# **createLighthouseReport**
> LighthouseReportResponse createLighthouseReport(lighthouseReportRequest)

Enqueue a paid Lighthouse report for one URL or audit sample.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration,
    LighthouseReportRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let lighthouseReportRequest: LighthouseReportRequest; //

const { status, data } = await apiInstance.createLighthouseReport(
    domainId,
    workspaceId,
    lighthouseReportRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **lighthouseReportRequest** | **LighthouseReportRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LighthouseReportResponse**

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

# **createSiteAuditSitemapDiscovery**
> SiteAuditSitemapDiscoveryResponse createSiteAuditSitemapDiscovery(requestBody)

Queue bounded sitemap discovery before selecting files to read.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let requestBody: { [key: string]: any; }; //

const { status, data } = await apiInstance.createSiteAuditSitemapDiscovery(
    domainId,
    workspaceId,
    requestBody
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **requestBody** | **{ [key: string]: any; }**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditSitemapDiscoveryResponse**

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

# **exportSiteAuditRuleLinks**
> SiteAuditRuleLinksResponse exportSiteAuditRuleLinks()

Return every edge the filter matches, unpaged, for the table\'s CSV export.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let runId: string; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let authoredOnly: boolean; // (optional) (default to true)
let sort: string; // (optional) (default to 'links')
let descending: boolean; // (optional) (default to true)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.exportSiteAuditRuleLinks(
    domainId,
    workspaceId,
    filter,
    runId,
    ruleId,
    authoredOnly,
    sort,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **authoredOnly** | [**boolean**] |  | (optional) defaults to true|
| **sort** | [**string**] |  | (optional) defaults to 'links'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**SiteAuditRuleLinksResponse**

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

# **exportSiteAuditSignalPages**
> SiteAuditSignalPagesResponse exportSiteAuditSignalPages()

Return a capped, unpaged URL list for signal CSV export.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let signal: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)
let sort: string; // (optional) (default to 'signal_value')
let descending: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.exportSiteAuditSignalPages(
    domainId,
    signal,
    workspaceId,
    runId,
    sort,
    descending
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **signal** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | [**string**] |  | (optional) defaults to 'signal_value'|
| **descending** | [**boolean**] |  | (optional) defaults to false|


### Return type

**SiteAuditSignalPagesResponse**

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

# **getLighthouseReport**
> LighthouseReportResponse getLighthouseReport()

Read one tenant-scoped Lighthouse report or exact page result.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let reportId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let pageUrl: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getLighthouseReport(
    domainId,
    reportId,
    workspaceId,
    pageUrl
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **reportId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **pageUrl** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LighthouseReportResponse**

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

# **getSiteAuditAnchorAlignment**
> SiteAuditAnchorAlignmentResponse getSiteAuditAnchorAlignment()

Compare internal anchors with organic queries and paid search terms.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let url: string; // (default to undefined)

const { status, data } = await apiInstance.getSiteAuditAnchorAlignment(
    domainId,
    workspaceId,
    url
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **url** | [**string**] |  | defaults to undefined|


### Return type

**SiteAuditAnchorAlignmentResponse**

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

# **getSiteAuditAnchorTexts**
> SiteAuditAnchorTextsResponse getSiteAuditAnchorTexts()

Return what a domain\'s internal anchors say and what they break.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)
let linkType: string; //Which links to count: all, editorial, furniture, or one placement (optional) (default to 'all')

const { status, data } = await apiInstance.getSiteAuditAnchorTexts(
    domainId,
    workspaceId,
    runId,
    linkType
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **linkType** | [**string**] | Which links to count: all, editorial, furniture, or one placement | (optional) defaults to 'all'|


### Return type

**SiteAuditAnchorTextsResponse**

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

# **getSiteAuditInternalLinks**
> SiteAuditInternalLinksResponse getSiteAuditInternalLinks()

Return how a finished scan\'s internal links are spread and what they earn.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let startDate: string; //Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday (optional) (default to undefined)
let endDate: string; //End of the traffic window (UTC, inclusive) (optional) (default to undefined)
let runId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSiteAuditInternalLinks(
    domainId,
    workspaceId,
    startDate,
    endDate,
    runId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **startDate** | [**string**] | Start of the traffic window (UTC); omit both start_date and end_date for a trailing 28-day window ending yesterday | (optional) defaults to undefined|
| **endDate** | [**string**] | End of the traffic window (UTC, inclusive) | (optional) defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditInternalLinksResponse**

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

# **getSiteAuditLiveResults**
> SiteAuditLiveResponse getSiteAuditLiveResults()

Return durable extraction facts while one audit run is live.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: 'url' | 'status' | 'response_ms' | 'word_count' | 'fetched_at' | 'internal_links' | 'external_links'; // (optional) (default to undefined)
let descending: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSiteAuditLiveResults(
    domainId,
    runId,
    workspaceId,
    limit,
    offset,
    sort,
    descending,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | [**&#39;url&#39; | &#39;status&#39; | &#39;response_ms&#39; | &#39;word_count&#39; | &#39;fetched_at&#39; | &#39;internal_links&#39; | &#39;external_links&#39;**]**Array<&#39;url&#39; &#124; &#39;status&#39; &#124; &#39;response_ms&#39; &#124; &#39;word_count&#39; &#124; &#39;fetched_at&#39; &#124; &#39;internal_links&#39; &#124; &#39;external_links&#39;>** |  | (optional) defaults to undefined|
| **descending** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditLiveResponse**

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

# **getSiteAuditOverview**
> SiteAuditOverviewResponse getSiteAuditOverview()

Return technical, issue, and graph headlines for a finished scan.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSiteAuditOverview(
    domainId,
    workspaceId,
    runId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditOverviewResponse**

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

# **getSiteAuditResponseTimes**
> SiteAuditResponseTimesResponse getSiteAuditResponseTimes()

Return response-time percentiles and failures for a finished scan.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSiteAuditResponseTimes(
    domainId,
    workspaceId,
    runId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditResponseTimesResponse**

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

# **getSiteAuditRuleLinkDrift**
> SiteAuditRuleLinkDriftResponse getSiteAuditRuleLinkDrift()

Return drift averages, bands and the traffic heat map behind the charts.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let runId: string; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let authoredOnly: boolean; // (optional) (default to true)

const { status, data } = await apiInstance.getSiteAuditRuleLinkDrift(
    domainId,
    workspaceId,
    filter,
    runId,
    ruleId,
    authoredOnly
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **authoredOnly** | [**boolean**] |  | (optional) defaults to true|


### Return type

**SiteAuditRuleLinkDriftResponse**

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

# **getSiteAuditRun**
> SiteAuditRunSchema getSiteAuditRun()

Return one scan and its current progress.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getSiteAuditRun(
    domainId,
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditRunSchema**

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

# **getSiteAuditSignalCorrelations**
> SiteAuditSignalCorrelationsResponse getSiteAuditSignalCorrelations()

Compare audit page signals with recent organic search positions.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getSiteAuditSignalCorrelations(
    domainId,
    workspaceId,
    runId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditSignalCorrelationsResponse**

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

# **getSiteAuditSignalPages**
> SiteAuditSignalPagesResponse getSiteAuditSignalPages()

List audited URLs and their value for one signal.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let signal: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: string; // (optional) (default to 'signal_value')
let descending: boolean; // (optional) (default to false)

const { status, data } = await apiInstance.getSiteAuditSignalPages(
    domainId,
    signal,
    workspaceId,
    runId,
    limit,
    offset,
    sort,
    descending
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **signal** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | [**string**] |  | (optional) defaults to 'signal_value'|
| **descending** | [**boolean**] |  | (optional) defaults to false|


### Return type

**SiteAuditSignalPagesResponse**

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

# **getSiteAuditSitemapDiscovery**
> SiteAuditSitemapDiscoveryResponse getSiteAuditSitemapDiscovery()

Poll inventory, selected-file progress, expiry and recoverable errors.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let discoveryId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getSiteAuditSitemapDiscovery(
    domainId,
    discoveryId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **discoveryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditSitemapDiscoveryResponse**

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

# **getSiteAuditVocabulary**
> SiteAuditVocabularyResponse getSiteAuditVocabulary()

Return the words a domain links with beside the words it is found by.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)
let linkType: string; //Which links to count: all, editorial, furniture, or one placement (optional) (default to 'all')
let source: string; //Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed (optional) (default to 'organic')

const { status, data } = await apiInstance.getSiteAuditVocabulary(
    domainId,
    workspaceId,
    runId,
    linkType,
    source
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **linkType** | [**string**] | Which links to count: all, editorial, furniture, or one placement | (optional) defaults to 'all'|
| **source** | [**string**] | Which vocabulary to compare against: organic search terms, the paid keywords bid on, or the paid search terms people typed | (optional) defaults to 'organic'|


### Return type

**SiteAuditVocabularyResponse**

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

# **listLighthouseReports**
> LighthouseReportHistoryResponse listLighthouseReports()

List durable Lighthouse executions newest first.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cursor: string; // (optional) (default to undefined)
let limit: number; // (optional) (default to 20)

const { status, data } = await apiInstance.listLighthouseReports(
    domainId,
    workspaceId,
    cursor,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **cursor** | [**string**] |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 20|


### Return type

**LighthouseReportHistoryResponse**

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

# **listSiteAuditIssues**
> SiteAuditIssuesResponse listSiteAuditIssues()

List pages that trip one issue code.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let code: string; //Issue code from the site-audit overview (default to undefined)
let runId: string; // (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: 'url' | 'status' | 'title' | 'pagerank' | 'inbound' | 'depth'; // (optional) (default to undefined)
let descending: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.listSiteAuditIssues(
    domainId,
    workspaceId,
    code,
    runId,
    limit,
    offset,
    sort,
    descending,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **code** | [**string**] | Issue code from the site-audit overview | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | [**&#39;url&#39; | &#39;status&#39; | &#39;title&#39; | &#39;pagerank&#39; | &#39;inbound&#39; | &#39;depth&#39;**]**Array<&#39;url&#39; &#124; &#39;status&#39; &#124; &#39;title&#39; &#124; &#39;pagerank&#39; &#124; &#39;inbound&#39; &#124; &#39;depth&#39;>** |  | (optional) defaults to undefined|
| **descending** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditIssuesResponse**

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

# **listSiteAuditOutboundDomains**
> SiteAuditOutboundDomainsResponse listSiteAuditOutboundDomains()

List the foreign domains receiving the domain\'s outbound links.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let sort: 'host' | 'links' | 'source_pages' | 'nofollow_links' | 'first_seen' | 'last_seen'; // (optional) (default to undefined)
let descending: boolean; // (optional) (default to undefined)
let search: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.listSiteAuditOutboundDomains(
    domainId,
    workspaceId,
    limit,
    offset,
    sort,
    descending,
    search
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **sort** | [**&#39;host&#39; | &#39;links&#39; | &#39;source_pages&#39; | &#39;nofollow_links&#39; | &#39;first_seen&#39; | &#39;last_seen&#39;**]**Array<&#39;host&#39; &#124; &#39;links&#39; &#124; &#39;source_pages&#39; &#124; &#39;nofollow_links&#39; &#124; &#39;first_seen&#39; &#124; &#39;last_seen&#39;>** |  | (optional) defaults to undefined|
| **descending** | [**boolean**] |  | (optional) defaults to undefined|
| **search** | [**string**] |  | (optional) defaults to undefined|


### Return type

**SiteAuditOutboundDomainsResponse**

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

# **listSiteAuditPageLinks**
> SiteAuditLinksResponse listSiteAuditPageLinks()

List current or historical inbound or outbound page links.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let url: string; // (default to undefined)
let direction: string; // (optional) (default to 'inbound')
let includeRemoved: boolean; // (optional) (default to false)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listSiteAuditPageLinks(
    domainId,
    workspaceId,
    url,
    direction,
    includeRemoved,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **url** | [**string**] |  | defaults to undefined|
| **direction** | [**string**] |  | (optional) defaults to 'inbound'|
| **includeRemoved** | [**boolean**] |  | (optional) defaults to false|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**SiteAuditLinksResponse**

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

# **listSiteAuditPages**
> SiteAuditPagesResponse listSiteAuditPages()

List one scan\'s pages alongside internal-link and traffic metrics.  `filter` stacks conditions on the page itself: `inbound_internal:lte:0` for orphans, `in_sitemap:is:yes`, `click_depth:gte:4`, `organic_clicks:lte:0`, `page:contains:/blog/`, and the paid and impression equivalents. The same list the link-rule import wizard\'s page step sends, so what a reader sees while choosing pages is what the import narrows by.  `page_type`, `content_format` and `content_angle` narrow on the three page labels instead, each independently. A page with no stored label on a narrowed axis is left out rather than kept, because the filter asks for pages that *are* that kind.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let runId: string; // (optional) (default to undefined)
let sort: 'pagerank' | 'inbound' | 'organic_clicks' | 'organic_impressions' | 'paid_clicks' | 'depth' | 'issues' | 'link_equity_gap' | 'fetched' | 'url' | 'title' | 'status' | 'response_ms' | 'word_count' | 'outbound'; // (optional) (default to 'pagerank')
let descending: boolean; // (optional) (default to true)
let search: string; // (optional) (default to undefined)
let pageType: string; // (optional) (default to undefined)
let contentFormat: string; // (optional) (default to undefined)
let contentAngle: string; // (optional) (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listSiteAuditPages(
    domainId,
    workspaceId,
    runId,
    sort,
    descending,
    search,
    pageType,
    contentFormat,
    contentAngle,
    filter,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **sort** | [**&#39;pagerank&#39; | &#39;inbound&#39; | &#39;organic_clicks&#39; | &#39;organic_impressions&#39; | &#39;paid_clicks&#39; | &#39;depth&#39; | &#39;issues&#39; | &#39;link_equity_gap&#39; | &#39;fetched&#39; | &#39;url&#39; | &#39;title&#39; | &#39;status&#39; | &#39;response_ms&#39; | &#39;word_count&#39; | &#39;outbound&#39;**]**Array<&#39;pagerank&#39; &#124; &#39;inbound&#39; &#124; &#39;organic_clicks&#39; &#124; &#39;organic_impressions&#39; &#124; &#39;paid_clicks&#39; &#124; &#39;depth&#39; &#124; &#39;issues&#39; &#124; &#39;link_equity_gap&#39; &#124; &#39;fetched&#39; &#124; &#39;url&#39; &#124; &#39;title&#39; &#124; &#39;status&#39; &#124; &#39;response_ms&#39; &#124; &#39;word_count&#39; &#124; &#39;outbound&#39;>** |  | (optional) defaults to 'pagerank'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **search** | [**string**] |  | (optional) defaults to undefined|
| **pageType** | [**string**] |  | (optional) defaults to undefined|
| **contentFormat** | [**string**] |  | (optional) defaults to undefined|
| **contentAngle** | [**string**] |  | (optional) defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**SiteAuditPagesResponse**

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

# **listSiteAuditRuleLinks**
> SiteAuditRuleLinksResponse listSiteAuditRuleLinks()

List internal edges, decorated with the link-building rule behind each.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let filter: Array<string>; // (optional) (default to undefined)
let runId: string; // (optional) (default to undefined)
let ruleId: string; // (optional) (default to undefined)
let authoredOnly: boolean; // (optional) (default to true)
let sort: string; // (optional) (default to 'links')
let descending: boolean; // (optional) (default to true)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listSiteAuditRuleLinks(
    domainId,
    workspaceId,
    filter,
    runId,
    ruleId,
    authoredOnly,
    sort,
    descending,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **filter** | **Array&lt;string&gt;** |  | (optional) defaults to undefined|
| **runId** | [**string**] |  | (optional) defaults to undefined|
| **ruleId** | [**string**] |  | (optional) defaults to undefined|
| **authoredOnly** | [**boolean**] |  | (optional) defaults to true|
| **sort** | [**string**] |  | (optional) defaults to 'links'|
| **descending** | [**boolean**] |  | (optional) defaults to true|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**SiteAuditRuleLinksResponse**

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

# **listSiteAuditRuns**
> SiteAuditRunsResponse listSiteAuditRuns()

List the domain\'s scheduled, active, and completed scans.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 20)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listSiteAuditRuns(
    domainId,
    workspaceId,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 20|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**SiteAuditRunsResponse**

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

# **quoteSiteAudit**
> SiteAuditQuoteResponse quoteSiteAudit(siteAuditQuoteRequest)

Price a scan before it is confirmed or scheduled.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration,
    SiteAuditQuoteRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let siteAuditQuoteRequest: SiteAuditQuoteRequest; //

const { status, data } = await apiInstance.quoteSiteAudit(
    domainId,
    workspaceId,
    siteAuditQuoteRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **siteAuditQuoteRequest** | **SiteAuditQuoteRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditQuoteResponse**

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

# **readSiteAuditSitemapDiscovery**
> SiteAuditSitemapDiscoveryResponse readSiteAuditSitemapDiscovery(siteAuditSitemapReadRequest)

Read selected discovered files, optionally retrying failed files.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration,
    SiteAuditSitemapReadRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let discoveryId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let siteAuditSitemapReadRequest: SiteAuditSitemapReadRequest; //

const { status, data } = await apiInstance.readSiteAuditSitemapDiscovery(
    domainId,
    discoveryId,
    workspaceId,
    siteAuditSitemapReadRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **siteAuditSitemapReadRequest** | **SiteAuditSitemapReadRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **discoveryId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditSitemapDiscoveryResponse**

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

# **runSiteAuditNow**
> SiteAuditRunSchema runSiteAuditNow()

Start a scheduled periodic scan once now; the schedule stays as it is.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runSiteAuditNow(
    domainId,
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditRunSchema**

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

# **stopSiteAudit**
> SiteAuditStopResponse stopSiteAudit()

Request a graceful stop for one active scan.

### Example

```typescript
import {
    AmICitedSiteAuditApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditApi(configuration);

let domainId: string; // (default to undefined)
let runId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.stopSiteAudit(
    domainId,
    runId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **runId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**SiteAuditStopResponse**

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

