# AmICitedArticlesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**deleteAmicitedArticle**](#deleteamicitedarticle) | **DELETE** /v2/amicited/articles/{article_id} | Delete Amicited Article|
|[**exportAmicitedArticle**](#exportamicitedarticle) | **GET** /v2/amicited/articles/{article_id}/export | Export Amicited Article|
|[**generateAmicitedArticle**](#generateamicitedarticle) | **POST** /v2/amicited/articles/generate | Generate Amicited Article|
|[**getAmicitedArticle**](#getamicitedarticle) | **GET** /v2/amicited/articles/{article_id} | Get Amicited Article|
|[**listAmicitedArticlePrompts**](#listamicitedarticleprompts) | **GET** /v2/amicited/articles/{article_id}/prompts | List Amicited Article Prompts|
|[**listAmicitedArticles**](#listamicitedarticles) | **GET** /v2/amicited/articles | List Amicited Articles|
|[**retryAmicitedArticle**](#retryamicitedarticle) | **POST** /v2/amicited/articles/{article_id}/retry | Retry Amicited Article|
|[**setAmicitedArticlePublicShare**](#setamicitedarticlepublicshare) | **PATCH** /v2/amicited/articles/{article_id}/public-share | Set Amicited Article Public Share|
|[**updateAmicitedArticle**](#updateamicitedarticle) | **PATCH** /v2/amicited/articles/{article_id} | Update Amicited Article|

# **deleteAmicitedArticle**
> Completed deleteAmicitedArticle()

Delete an AmICited article.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedArticle(
    articleId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**Completed**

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

# **exportAmicitedArticle**
> exportAmicitedArticle()

Download the article rendered as Markdown, HTML, PDF, or DOCX.  The rendered bytes are returned in full (already materialized in memory) with an ``attachment`` ``Content-Disposition`` so browsers save the file. Non-ASCII filenames use RFC 5987 ``filename*``; the ASCII ``filename`` fallback for older clients keeps the extension and degrades to ``article.<ext>`` when the title transliterates to nothing.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let format: ArticleExportFormat; //Export format: markdown, html, pdf, or doc (default to undefined)

const { status, data } = await apiInstance.exportAmicitedArticle(
    articleId,
    workspaceId,
    domainId,
    format
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **format** | **ArticleExportFormat** | Export format: markdown, html, pdf, or doc | defaults to undefined|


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

# **generateAmicitedArticle**
> AmICitedArticleResponse generateAmicitedArticle(amICitedArticleGenerateRequest)

Generate an AmICited article from a domain\'s tracked prompts.  Persists the article in the ``generating`` status with a snapshot of the generation settings and enqueues the background generation task; the draft body is filled in asynchronously, so the record is returned immediately and is queryable via ``GET`` while it drafts.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration,
    AmICitedArticleGenerateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedArticleGenerateRequest: AmICitedArticleGenerateRequest; //

const { status, data } = await apiInstance.generateAmicitedArticle(
    workspaceId,
    amICitedArticleGenerateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedArticleGenerateRequest** | **AmICitedArticleGenerateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticleResponse**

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

# **getAmicitedArticle**
> AmICitedArticleResponse getAmicitedArticle()

Get a single AmICited article by ID, including its Markdown body.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getAmicitedArticle(
    articleId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticleResponse**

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

# **listAmicitedArticlePrompts**
> AmICitedArticlePromptsResponse listAmicitedArticlePrompts()

Return the tracked prompts an article was generated from (issue #6738).

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedArticlePrompts(
    articleId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticlePromptsResponse**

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

# **listAmicitedArticles**
> AmICitedArticleListResponse listAmicitedArticles()

List the workspace\'s AmICited articles for a domain.  The response also carries ``monthly_count`` — the number of articles created this month in the workspace — for the dashboard\'s usage indicator. Pass ``tag_id`` to filter by a single workspace tag (category), and ``search`` to match words in the title.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain ID (default to undefined)
let tagId: string; //Optional tag filter (optional) (default to undefined)
let search: string; //Case-insensitive substring of the title (optional) (default to undefined)
let limit: number; // (optional) (default to 50)
let offset: number; // (optional) (default to 0)

const { status, data } = await apiInstance.listAmicitedArticles(
    workspaceId,
    domainId,
    tagId,
    search,
    limit,
    offset
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain ID | defaults to undefined|
| **tagId** | [**string**] | Optional tag filter | (optional) defaults to undefined|
| **search** | [**string**] | Case-insensitive substring of the title | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 50|
| **offset** | [**number**] |  | (optional) defaults to 0|


### Return type

**AmICitedArticleListResponse**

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

# **retryAmicitedArticle**
> AmICitedArticleResponse retryAmicitedArticle()

Reset a failed article to ``generating`` and re-enqueue generation.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.retryAmicitedArticle(
    articleId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticleResponse**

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

# **setAmicitedArticlePublicShare**
> AmICitedArticleResponse setAmicitedArticlePublicShare(amICitedArticlePublicShareRequest)

Grant or revoke public-share consent for an article.  On grant, an unguessable ``public_share_id`` is minted (if not already set) so the article is publicly readable at the public URL. On revoke, the token is cleared and the public URL immediately stops resolving.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration,
    AmICitedArticlePublicShareRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let amICitedArticlePublicShareRequest: AmICitedArticlePublicShareRequest; //

const { status, data } = await apiInstance.setAmicitedArticlePublicShare(
    articleId,
    workspaceId,
    domainId,
    amICitedArticlePublicShareRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedArticlePublicShareRequest** | **AmICitedArticlePublicShareRequest**|  | |
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticleResponse**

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

# **updateAmicitedArticle**
> AmICitedArticleResponse updateAmicitedArticle(amICitedArticleUpdateRequest)

Apply an editor save to an AmICited article.  Only the provided fields (title / Markdown body / SEO meta / lifecycle status) are changed; the body is written to S3 server-side.

### Example

```typescript
import {
    AmICitedArticlesApi,
    Configuration,
    AmICitedArticleUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedArticlesApi(configuration);

let articleId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let amICitedArticleUpdateRequest: AmICitedArticleUpdateRequest; //

const { status, data } = await apiInstance.updateAmicitedArticle(
    articleId,
    workspaceId,
    domainId,
    amICitedArticleUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedArticleUpdateRequest** | **AmICitedArticleUpdateRequest**|  | |
| **articleId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedArticleResponse**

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

