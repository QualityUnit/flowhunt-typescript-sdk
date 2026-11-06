# AmICitedSentimentApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getSentiment**](#getsentiment) | **GET** /v2/amicited/analytics/sentiment | Get Sentiment|
|[**getSentimentAnswer**](#getsentimentanswer) | **GET** /v2/amicited/analytics/sentiment/answer | Get Sentiment Answer|
|[**getSentimentMentions**](#getsentimentmentions) | **GET** /v2/amicited/analytics/sentiment/mentions | Get Sentiment Mentions|

# **getSentiment**
> AmICitedSentimentResponse getSentiment()

The Sentiment report: how favourably AI answers treat the domain\'s brand against the other brands they name, with share of voice beside sentiment per brand, the daily trend and the split by AI engine.

### Example

```typescript
import {
    AmICitedSentimentApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSentimentApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Restrict every figure to one AI engine (e.g. \'chatgpt\', \'google_ai_overview\'). Omit for all engines. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional) (default to undefined)

const { status, data } = await apiInstance.getSentiment(
    workspaceId,
    domainId,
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
| **domainId** | [**string**] | AmICited domain to report on | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Restrict every figure to one AI engine (e.g. \&#39;chatgpt\&#39;, \&#39;google_ai_overview\&#39;). Omit for all engines. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | (optional) defaults to undefined|


### Return type

**AmICitedSentimentResponse**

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

# **getSentimentAnswer**
> AmICitedSentimentAnswerResponse getSentimentAnswer()

One AI answer in full, with every brand it named and each one\'s score.

### Example

```typescript
import {
    AmICitedSentimentApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSentimentApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let responseId: string; //The answer a mention row points at. (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)

const { status, data } = await apiInstance.getSentimentAnswer(
    workspaceId,
    domainId,
    responseId,
    days,
    startDate,
    endDate
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to report on | defaults to undefined|
| **responseId** | [**string**] | The answer a mention row points at. | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|


### Return type

**AmICitedSentimentAnswerResponse**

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

# **getSentimentMentions**
> AmICitedSentimentMentionsResponse getSentimentMentions()

The scored brand mentions, lowest score first, each with the sentence of the answer that named the brand.

### Example

```typescript
import {
    AmICitedSentimentApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSentimentApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain to report on (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Restrict every figure to one AI engine (e.g. \'chatgpt\', \'google_ai_overview\'). Omit for all engines. (optional) (default to undefined)
let country: string; //Restrict results to a single tracking country (ISO alpha-2, e.g. \'US\', \'DE\'). Omit for all countries. (optional) (default to undefined)
let tagId: string; //Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. (optional) (default to undefined)
let brand: string; //One brand\'s normalized key, as the report\'s brand rows carry it. Omit for every brand. (optional) (default to undefined)
let limit: number; //Rows per page. (optional) (default to 25)
let offset: number; //Rows to skip. (optional) (default to 0)

const { status, data } = await apiInstance.getSentimentMentions(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country,
    tagId,
    brand,
    limit,
    offset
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
| **provider** | [**string**] | Restrict every figure to one AI engine (e.g. \&#39;chatgpt\&#39;, \&#39;google_ai_overview\&#39;). Omit for all engines. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict results to a single tracking country (ISO alpha-2, e.g. \&#39;US\&#39;, \&#39;DE\&#39;). Omit for all countries. | (optional) defaults to undefined|
| **tagId** | [**string**] | Restrict results to prompts assigned to this tag. Omit for all tagged and untagged prompts. | (optional) defaults to undefined|
| **brand** | [**string**] | One brand\&#39;s normalized key, as the report\&#39;s brand rows carry it. Omit for every brand. | (optional) defaults to undefined|
| **limit** | [**number**] | Rows per page. | (optional) defaults to 25|
| **offset** | [**number**] | Rows to skip. | (optional) defaults to 0|


### Return type

**AmICitedSentimentMentionsResponse**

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

