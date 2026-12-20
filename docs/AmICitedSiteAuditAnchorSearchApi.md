# AmICitedSiteAuditAnchorSearchApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAnchorSearchAnalysis**](#getanchorsearchanalysis) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses/{analysis_id} | Get Anchor Search Analysis|
|[**getSiteAuditAnchorSearchReport**](#getsiteauditanchorsearchreport) | **GET** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-report | Get Site Audit Anchor Search Report|
|[**startAnchorSearchAnalysis**](#startanchorsearchanalysis) | **POST** /v2/amicited/domains/{domain_id}/site-audit/anchor-search-analyses | Start Anchor Search Analysis|

# **getAnchorSearchAnalysis**
> AnchorSearchAnalysisResponse getAnchorSearchAnalysis()

Poll or page one tenant-bound analysis without rescanning source marts.

### Example

```typescript
import {
    AmICitedSiteAuditAnchorSearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditAnchorSearchApi(configuration);

let domainId: string; // (default to undefined)
let analysisId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let scope: AnchorSearchScope; // (optional) (default to undefined)
let matchMode: AnchorSearchMatchMode; // (optional) (default to undefined)
let sort: AnchorSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedAnchorSearchModelsSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 25)

const { status, data } = await apiInstance.getAnchorSearchAnalysis(
    domainId,
    analysisId,
    workspaceId,
    scope,
    matchMode,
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
| **analysisId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **scope** | **AnchorSearchScope** |  | (optional) defaults to undefined|
| **matchMode** | **AnchorSearchMatchMode** |  | (optional) defaults to undefined|
| **sort** | **AnchorSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedAnchorSearchModelsSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 25|


### Return type

**AnchorSearchAnalysisResponse**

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

# **getSiteAuditAnchorSearchReport**
> AnchorSearchAnalysisResponse getSiteAuditAnchorSearchReport()

Read the automatic report or coalesce one stable legacy backfill.

### Example

```typescript
import {
    AmICitedSiteAuditAnchorSearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditAnchorSearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let scope: AnchorSearchScope; // (optional) (default to undefined)
let matchMode: AnchorSearchMatchMode; // (optional) (default to undefined)
let sort: AnchorSearchSort; // (optional) (default to undefined)
let sortOrder: AppDomainAmicitedAnchorSearchModelsSortOrder; // (optional) (default to undefined)
let page: number; // (optional) (default to 1)
let pageSize: number; // (optional) (default to 25)

const { status, data } = await apiInstance.getSiteAuditAnchorSearchReport(
    domainId,
    workspaceId,
    scope,
    matchMode,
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
| **workspaceId** | [**string**] |  | defaults to undefined|
| **scope** | **AnchorSearchScope** |  | (optional) defaults to undefined|
| **matchMode** | **AnchorSearchMatchMode** |  | (optional) defaults to undefined|
| **sort** | **AnchorSearchSort** |  | (optional) defaults to undefined|
| **sortOrder** | **AppDomainAmicitedAnchorSearchModelsSortOrder** |  | (optional) defaults to undefined|
| **page** | [**number**] |  | (optional) defaults to 1|
| **pageSize** | [**number**] |  | (optional) defaults to 25|


### Return type

**AnchorSearchAnalysisResponse**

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

# **startAnchorSearchAnalysis**
> AnchorSearchAnalysisResponse startAnchorSearchAnalysis(anchorSearchAnalysisRequest)

Build both scopes and matching modes from one immutable graph snapshot.

### Example

```typescript
import {
    AmICitedSiteAuditAnchorSearchApi,
    Configuration,
    AnchorSearchAnalysisRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSiteAuditAnchorSearchApi(configuration);

let domainId: string; // (default to undefined)
let anchorSearchAnalysisRequest: AnchorSearchAnalysisRequest; //

const { status, data } = await apiInstance.startAnchorSearchAnalysis(
    domainId,
    anchorSearchAnalysisRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **anchorSearchAnalysisRequest** | **AnchorSearchAnalysisRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AnchorSearchAnalysisResponse**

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

