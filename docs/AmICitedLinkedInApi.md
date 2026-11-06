# AmICitedLinkedInApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAudience**](#getaudience) | **GET** /v2/amicited/linkedin-platform/audience | Get Audience|
|[**getBudgets**](#getbudgets) | **GET** /v2/amicited/linkedin-platform/budgets | Get Budgets|
|[**getCampaignGroups**](#getcampaigngroups) | **GET** /v2/amicited/linkedin-platform/campaign-groups | Get Campaign Groups|
|[**getCompanies**](#getcompanies) | **GET** /v2/amicited/linkedin-platform/companies | Get Companies|
|[**getConversions**](#getconversions) | **GET** /v2/amicited/linkedin-platform/conversions | Get Conversions|
|[**getCostTrends**](#getcosttrends) | **GET** /v2/amicited/linkedin-platform/cost-trends | Get Cost Trends|
|[**getCreatives**](#getcreatives) | **GET** /v2/amicited/linkedin-platform/creatives | Get Creatives|
|[**getFrequency**](#getfrequency) | **GET** /v2/amicited/linkedin-platform/frequency | Get Frequency|
|[**getLinkedinCampaigns**](#getlinkedincampaigns) | **GET** /v2/amicited/linkedin-platform/campaigns | Get Linkedin Campaigns|
|[**getLinkedinPerformance**](#getlinkedinperformance) | **GET** /v2/amicited/linkedin-platform/performance | Get Linkedin Performance|
|[**getMovers**](#getmovers) | **GET** /v2/amicited/linkedin-platform/movers | Get Movers|
|[**getPacing**](#getpacing) | **GET** /v2/amicited/linkedin-platform/pacing | Get Pacing|
|[**getRestatement**](#getrestatement) | **GET** /v2/amicited/linkedin-platform/restatement | Get Restatement|
|[**getWeekday**](#getweekday) | **GET** /v2/amicited/linkedin-platform/weekday | Get Weekday|

# **getAudience**
> LinkedInAudienceResponse getAudience()

Return LinkedIn audience segments for the selected pivot.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let pivot: 'MEMBER_SENIORITY' | 'MEMBER_JOB_FUNCTION' | 'MEMBER_INDUSTRY' | 'MEMBER_COMPANY_SIZE' | 'MEMBER_COMPANY'; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getAudience(
    workspaceId,
    domainId,
    startDate,
    endDate,
    pivot,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **startDate** | [**string**] |  | defaults to undefined|
| **endDate** | [**string**] |  | defaults to undefined|
| **pivot** | [**&#39;MEMBER_SENIORITY&#39; | &#39;MEMBER_JOB_FUNCTION&#39; | &#39;MEMBER_INDUSTRY&#39; | &#39;MEMBER_COMPANY_SIZE&#39; | &#39;MEMBER_COMPANY&#39;**]**Array<&#39;MEMBER_SENIORITY&#39; &#124; &#39;MEMBER_JOB_FUNCTION&#39; &#124; &#39;MEMBER_INDUSTRY&#39; &#124; &#39;MEMBER_COMPANY_SIZE&#39; &#124; &#39;MEMBER_COMPANY&#39;>** |  | defaults to undefined|
| **comparisonStartDate** | [**string**] |  | (optional) defaults to undefined|
| **comparisonEndDate** | [**string**] |  | (optional) defaults to undefined|
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInAudienceResponse**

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

# **getBudgets**
> LinkedInBudgetsResponse getBudgets()

Return LinkedIn campaign and campaign-group budget health.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getBudgets(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInBudgetsResponse**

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

# **getCampaignGroups**
> LinkedInCampaignGroupsResponse getCampaignGroups()

Return LinkedIn campaign groups ranked by spend.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCampaignGroups(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInCampaignGroupsResponse**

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

# **getCompanies**
> LinkedInCompaniesResponse getCompanies()

Return LinkedIn company engagement.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCompanies(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInCompaniesResponse**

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

# **getConversions**
> LinkedInConversionsResponse getConversions()

Return LinkedIn platform-reported conversion efficiency.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getConversions(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInConversionsResponse**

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

# **getCostTrends**
> LinkedInCostTrendsResponse getCostTrends()

Return monthly LinkedIn delivery costs and exchange-rate effects.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCostTrends(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInCostTrendsResponse**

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

# **getCreatives**
> LinkedInCreativesResponse getCreatives()

Return LinkedIn creatives with fatigue signals.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getCreatives(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInCreativesResponse**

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

# **getFrequency**
> LinkedInFrequencyResponse getFrequency()

Return rolling LinkedIn reach frequency and audience penetration.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)
let windowDays: number; // (optional) (default to 30)

const { status, data } = await apiInstance.getFrequency(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId,
    windowDays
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|
| **windowDays** | [**number**] |  | (optional) defaults to 30|


### Return type

**LinkedInFrequencyResponse**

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

# **getLinkedinCampaigns**
> LinkedInCampaignsResponse getLinkedinCampaigns()

Return LinkedIn campaigns ranked by spend.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getLinkedinCampaigns(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInCampaignsResponse**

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

# **getLinkedinPerformance**
> LinkedInPerformanceResponse getLinkedinPerformance()

Return LinkedIn Ads spend and delivery day by day.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getLinkedinPerformance(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInPerformanceResponse**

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

# **getMovers**
> LinkedInMoversResponse getMovers()

Return campaign-group movement against the previous window.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getMovers(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInMoversResponse**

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

# **getPacing**
> LinkedInPacingResponse getPacing()

Return monthly LinkedIn delivery pace and current-month projection.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getPacing(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInPacingResponse**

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

# **getRestatement**
> LinkedInRestatementResponse getRestatement()

Return LinkedIn conversion restatement maturity.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getRestatement(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInRestatementResponse**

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

# **getWeekday**
> LinkedInWeekdayResponse getWeekday()

Return LinkedIn delivery and conversions by ISO weekday.

### Example

```typescript
import {
    AmICitedLinkedInApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkedInApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let startDate: string; // (default to undefined)
let endDate: string; // (default to undefined)
let comparisonStartDate: string; // (optional) (default to undefined)
let comparisonEndDate: string; // (optional) (default to undefined)
let campaignId: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.getWeekday(
    workspaceId,
    domainId,
    startDate,
    endDate,
    comparisonStartDate,
    comparisonEndDate,
    campaignId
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
| **campaignId** | [**string**] |  | (optional) defaults to undefined|


### Return type

**LinkedInWeekdayResponse**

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

