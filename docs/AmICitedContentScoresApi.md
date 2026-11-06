# AmICitedContentScoresApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**exportContentScore**](#exportcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/export | Export Content Score|
|[**getContentScore**](#getcontentscore) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id} | Get Content Score|
|[**getContentScoreSignals**](#getcontentscoresignals) | **GET** /v2/amicited/domains/{domain_id}/content-scores/{score_id}/signals | Get Content Score Signals|
|[**listContentScores**](#listcontentscores) | **GET** /v2/amicited/domains/{domain_id}/content-scores | List Content Scores|
|[**requestContentScore**](#requestcontentscore) | **POST** /v2/amicited/domains/{domain_id}/content-scores | Request Content Score|

# **exportContentScore**
> exportContentScore()

Download a finished score as Markdown or PDF.  Filenames follow the article export: RFC 5987 ``filename*`` for non-ASCII keywords, with an ASCII ``filename`` fallback that keeps the extension.

### Example

```typescript
import {
    AmICitedContentScoresApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedContentScoresApi(configuration);

let domainId: string; // (default to undefined)
let scoreId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let format: ContentScoreExportFormat; //Export format: markdown or pdf (default to undefined)

const { status, data } = await apiInstance.exportContentScore(
    domainId,
    scoreId,
    workspaceId,
    format
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **scoreId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **format** | **ContentScoreExportFormat** | Export format: markdown or pdf | defaults to undefined|


### Return type

void (empty response body)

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

# **getContentScore**
> ContentScoreSchema getContentScore()

One score and, once finished, its result.

### Example

```typescript
import {
    AmICitedContentScoresApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedContentScoresApi(configuration);

let domainId: string; // (default to undefined)
let scoreId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let includeSignalComparison: boolean; // (optional) (default to true)

const { status, data } = await apiInstance.getContentScore(
    domainId,
    scoreId,
    workspaceId,
    includeSignalComparison
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **scoreId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **includeSignalComparison** | [**boolean**] |  | (optional) defaults to true|


### Return type

**ContentScoreSchema**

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

# **getContentScoreSignals**
> ContentScoreSignalsResponse getContentScoreSignals()

Read explained scoring signals in pages, preserving source/value alignment.  Consumer: the read-only get_content_score_signals MCP tool. Dashboard consumers continue using the complete detail response by default.

### Example

```typescript
import {
    AmICitedContentScoresApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedContentScoresApi(configuration);

let domainId: string; // (default to undefined)
let scoreId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 25)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.getContentScoreSignals(
    domainId,
    scoreId,
    workspaceId,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **scoreId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 25|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**ContentScoreSignalsResponse**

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

# **listContentScores**
> ContentScoresResponse listContentScores()

The domain\'s content scores, newest first.

### Example

```typescript
import {
    AmICitedContentScoresApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedContentScoresApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)
let articleId: string; //Only the scores of this article\'s text. (optional) (default to undefined)

const { status, data } = await apiInstance.listContentScores(
    domainId,
    workspaceId,
    limit,
    offset,
    articleId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **articleId** | [**string**] | Only the scores of this article\&#39;s text. | (optional) defaults to undefined|


### Return type

**ContentScoresResponse**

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

# **requestContentScore**
> ContentScoreSchema requestContentScore(contentScoreRequest)

Start scoring a page or draft; poll the returned score until it is done.

### Example

```typescript
import {
    AmICitedContentScoresApi,
    Configuration,
    ContentScoreRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedContentScoresApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let contentScoreRequest: ContentScoreRequest; //

const { status, data } = await apiInstance.requestContentScore(
    domainId,
    workspaceId,
    contentScoreRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **contentScoreRequest** | **ContentScoreRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**ContentScoreSchema**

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

