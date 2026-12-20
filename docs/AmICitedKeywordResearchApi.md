# AmICitedKeywordResearchApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getKeywordResearchHistoryItem**](#getkeywordresearchhistoryitem) | **GET** /v2/amicited/keyword-research/history/{search_id} | Get Keyword Research History Item|
|[**listKeywordResearchHistory**](#listkeywordresearchhistory) | **GET** /v2/amicited/keyword-research/history | List Keyword Research History|
|[**searchKeywords**](#searchkeywords) | **POST** /v2/amicited/keyword-research/search | Search Keywords|
|[**suggestSeedKeywords**](#suggestseedkeywords) | **POST** /v2/amicited/keyword-research/seed-suggestions | Suggest Seed Keywords|

# **getKeywordResearchHistoryItem**
> KeywordResearchResultResponse getKeywordResearchHistoryItem()

Return one of the caller\'s past searches with its rows.

### Example

```typescript
import {
    AmICitedKeywordResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordResearchApi(configuration);

let searchId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getKeywordResearchHistoryItem(
    searchId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **searchId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**KeywordResearchResultResponse**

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

# **listKeywordResearchHistory**
> KeywordResearchHistoryResponse listKeywordResearchHistory()

Return the caller\'s latest searches on the domain.

### Example

```typescript
import {
    AmICitedKeywordResearchApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordResearchApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.listKeywordResearchHistory(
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

**KeywordResearchHistoryResponse**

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

# **searchKeywords**
> KeywordResearchResultResponse searchKeywords(keywordResearchSearchRequest)

Return related keywords with volume, difficulty, CPC and bids.

### Example

```typescript
import {
    AmICitedKeywordResearchApi,
    Configuration,
    KeywordResearchSearchRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordResearchApi(configuration);

let keywordResearchSearchRequest: KeywordResearchSearchRequest; //

const { status, data } = await apiInstance.searchKeywords(
    keywordResearchSearchRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordResearchSearchRequest** | **KeywordResearchSearchRequest**|  | |


### Return type

**KeywordResearchResultResponse**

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

# **suggestSeedKeywords**
> KeywordSeedSuggestions suggestSeedKeywords(keywordSeedSuggestionsRequest)

Return up to 20 AI-suggested seed keywords for a topic.

### Example

```typescript
import {
    AmICitedKeywordResearchApi,
    Configuration,
    KeywordSeedSuggestionsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordResearchApi(configuration);

let keywordSeedSuggestionsRequest: KeywordSeedSuggestionsRequest; //

const { status, data } = await apiInstance.suggestSeedKeywords(
    keywordSeedSuggestionsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordSeedSuggestionsRequest** | **KeywordSeedSuggestionsRequest**|  | |


### Return type

**KeywordSeedSuggestions**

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

