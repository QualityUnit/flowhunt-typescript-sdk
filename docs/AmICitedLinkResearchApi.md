# AmICitedLinkResearchApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addLinkProspect**](#addlinkprospect) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects | Add Link Prospect|
|[**getAuthorityFlow**](#getauthorityflow) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/authority-flow | Get Authority Flow|
|[**getBrokenPages**](#getbrokenpages) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Get Broken Pages|
|[**getCompetitorBacklinks**](#getcompetitorbacklinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Get Competitor Backlinks|
|[**getCompetitorGap**](#getcompetitorgap) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Get Competitor Gap|
|[**getCompetitorGapPages**](#getcompetitorgappages) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Get Competitor Gap Pages|
|[**getPartnerNetwork**](#getpartnernetwork) | **GET** /v2/amicited/domains/{domain_id}/link-research/partner-network | Get Partner Network|
|[**listCitedProspects**](#listcitedprospects) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/cited | List Cited Prospects|
|[**listCompetitorBacklinkLookups**](#listcompetitorbacklinklookups) | **GET** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks | List Competitor Backlink Lookups|
|[**listLostLinks**](#listlostlinks) | **GET** /v2/amicited/domains/{domain_id}/link-research/reclaim/lost-links | List Lost Links|
|[**refreshBacklinkPages**](#refreshbacklinkpages) | **POST** /v2/amicited/domains/{domain_id}/link-research/reclaim/broken-pages | Refresh Backlink Pages|
|[**runCompetitorBacklinks**](#runcompetitorbacklinks) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-backlinks/report | Run Competitor Backlinks|
|[**runCompetitorGap**](#runcompetitorgap) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap | Run Competitor Gap|
|[**runCompetitorGapPages**](#runcompetitorgappages) | **POST** /v2/amicited/domains/{domain_id}/link-research/prospects/competitor-gap/pages | Run Competitor Gap Pages|
|[**runPartnerNetwork**](#runpartnernetwork) | **POST** /v2/amicited/domains/{domain_id}/link-research/partner-network | Run Partner Network|

# **addLinkProspect**
> LinkProspectAddResponse addLinkProspect(linkProspectAddRequest)

Keep a site as a prospect partner, or return the partner offering it.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration,
    LinkProspectAddRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkProspectAddRequest: LinkProspectAddRequest; //

const { status, data } = await apiInstance.addLinkProspect(
    domainId,
    workspaceId,
    linkProspectAddRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkProspectAddRequest** | **LinkProspectAddRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkProspectAddResponse**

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

# **getAuthorityFlow**
> AuthorityFlowResponse getAuthorityFlow()

Return the most linked pages and the priority pages they do not link to.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getAuthorityFlow(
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

**AuthorityFlowResponse**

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

# **getBrokenPages**
> BrokenPagesResponse getBrokenPages()

Return the stored erroring pages that other sites link to.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBrokenPages(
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

**BrokenPagesResponse**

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

# **getCompetitorBacklinks**
> CompetitorBacklinksResponse getCompetitorBacklinks()

Return the stored referring sites and backlinks of one competitor.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let competitor: string; //Competitor domain (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getCompetitorBacklinks(
    domainId,
    competitor,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **competitor** | [**string**] | Competitor domain | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CompetitorBacklinksResponse**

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

# **getCompetitorGap**
> CompetitorGapResponse getCompetitorGap()

Return the stored list of sites linking to competitors and not to us.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getCompetitorGap(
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

**CompetitorGapResponse**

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

# **getCompetitorGapPages**
> CompetitorGapPagesResponse getCompetitorGapPages()

Return the stored pages of one gap site that link to the competitors.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let site: string; //Gap site (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getCompetitorGapPages(
    domainId,
    site,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **site** | [**string**] | Gap site | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CompetitorGapPagesResponse**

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

# **getPartnerNetwork**
> PartnerNetworkResponse getPartnerNetwork()

Return the stored map of links between partners and the domain.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getPartnerNetwork(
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

**PartnerNetworkResponse**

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

# **listCitedProspects**
> CitedProspectsResponse listCitedProspects()

Return third-party pages AI answers cite, most answers without us first.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let startDate: string; //First day; 90 days back (optional) (default to undefined)
let endDate: string; //Last day; today (optional) (default to undefined)
let offset: number; // (optional) (default to 0)
let limit: number; // (optional) (default to 25)

const { status, data } = await apiInstance.listCitedProspects(
    domainId,
    workspaceId,
    startDate,
    endDate,
    offset,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **startDate** | [**string**] | First day; 90 days back | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day; today | (optional) defaults to undefined|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **limit** | [**number**] |  | (optional) defaults to 25|


### Return type

**CitedProspectsResponse**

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

# **listCompetitorBacklinkLookups**
> CompetitorBacklinkLookupsResponse listCompetitorBacklinkLookups()

Return the competitors with stored backlinks and the saved competitors.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listCompetitorBacklinkLookups(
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

**CompetitorBacklinkLookupsResponse**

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

# **listLostLinks**
> LostLinksResponse listLostLinks()

Return lost and downgraded monitored links, most traffic first.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listLostLinks(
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

**LostLinksResponse**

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

# **refreshBacklinkPages**
> BrokenPagesResponse refreshBacklinkPages()

Read the domain\'s linked pages from the backlink index; costs credits.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.refreshBacklinkPages(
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

**BrokenPagesResponse**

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

# **runCompetitorBacklinks**
> CompetitorBacklinksResponse runCompetitorBacklinks()

Read one competitor\'s backlinks from the backlink index; costs credits.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let competitor: string; //Competitor domain (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runCompetitorBacklinks(
    domainId,
    competitor,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **competitor** | [**string**] | Competitor domain | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CompetitorBacklinksResponse**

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

# **runCompetitorGap**
> CompetitorGapResponse runCompetitorGap()

Read the competitor gap from the backlink index; costs credits.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runCompetitorGap(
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

**CompetitorGapResponse**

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

# **runCompetitorGapPages**
> CompetitorGapPagesResponse runCompetitorGapPages()

Read one gap site\'s pages from the backlink index; costs credits.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let site: string; //Gap site (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runCompetitorGapPages(
    domainId,
    site,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **site** | [**string**] | Gap site | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CompetitorGapPagesResponse**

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

# **runPartnerNetwork**
> PartnerNetworkResponse runPartnerNetwork()

Scan links between partners in the backlink index; costs credits.

### Example

```typescript
import {
    AmICitedLinkResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkResearchApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.runPartnerNetwork(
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

**PartnerNetworkResponse**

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

