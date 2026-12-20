# AmICitedKeywordPlannerApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**discoverKeywordIdeas**](#discoverkeywordideas) | **POST** /v2/amicited/keyword-planner/ideas | Discover Keyword Ideas|
|[**getKeywordPlannerDemand**](#getkeywordplannerdemand) | **POST** /v2/amicited/keyword-planner/demand | Get Keyword Planner Demand|
|[**getKeywordPlannerStatus**](#getkeywordplannerstatus) | **GET** /v2/amicited/keyword-planner/status | Get Keyword Planner Status|
|[**getPromptKeywordResearch**](#getpromptkeywordresearch) | **GET** /v2/amicited/keyword-planner/prompt-research | Get Prompt Keyword Research|
|[**researchPromptKeywords**](#researchpromptkeywords) | **POST** /v2/amicited/keyword-planner/prompt-research | Research Prompt Keywords|

# **discoverKeywordIdeas**
> KeywordIdeasPage discoverKeywordIdeas(keywordIdeasRequest)

Return keyword ideas from seed keywords, a landing page, or both.

### Example

```typescript
import {
    AmICitedKeywordPlannerApi,
    Configuration,
    KeywordIdeasRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordPlannerApi(configuration);

let keywordIdeasRequest: KeywordIdeasRequest; //

const { status, data } = await apiInstance.discoverKeywordIdeas(
    keywordIdeasRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordIdeasRequest** | **KeywordIdeasRequest**|  | |


### Return type

**KeywordIdeasPage**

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

# **getKeywordPlannerDemand**
> QueryDemandResult getKeywordPlannerDemand(queryDemandRequest)

Return Planner search demand for selected queries.

### Example

```typescript
import {
    AmICitedKeywordPlannerApi,
    Configuration,
    QueryDemandRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordPlannerApi(configuration);

let queryDemandRequest: QueryDemandRequest; //

const { status, data } = await apiInstance.getKeywordPlannerDemand(
    queryDemandRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **queryDemandRequest** | **QueryDemandRequest**|  | |


### Return type

**QueryDemandResult**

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

# **getKeywordPlannerStatus**
> PlannerStatus getKeywordPlannerStatus()

Return whether the domain can use Keyword Planner, and today\'s usage.

### Example

```typescript
import {
    AmICitedKeywordPlannerApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordPlannerApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getKeywordPlannerStatus(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**PlannerStatus**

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

# **getPromptKeywordResearch**
> PromptKeywordResearchView getPromptKeywordResearch()

Return a prompt\'s stored Keyword Planner research, without calling Google.

### Example

```typescript
import {
    AmICitedKeywordPlannerApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordPlannerApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let promptId: string; // (default to undefined)

const { status, data } = await apiInstance.getPromptKeywordResearch(
    workspaceId,
    domainId,
    promptId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **promptId** | [**string**] |  | defaults to undefined|


### Return type

**PromptKeywordResearchView**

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

# **researchPromptKeywords**
> PromptKeywordResearchView researchPromptKeywords(promptKeywordResearchQuery)

Research a prompt\'s keywords unless it was researched in the last 180 days.

### Example

```typescript
import {
    AmICitedKeywordPlannerApi,
    Configuration,
    PromptKeywordResearchQuery
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordPlannerApi(configuration);

let promptKeywordResearchQuery: PromptKeywordResearchQuery; //

const { status, data } = await apiInstance.researchPromptKeywords(
    promptKeywordResearchQuery
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **promptKeywordResearchQuery** | **PromptKeywordResearchQuery**|  | |


### Return type

**PromptKeywordResearchView**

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

