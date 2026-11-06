# AmICitedPublicArticlesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**getAmicitedPublicArticle**](#getamicitedpublicarticle) | **GET** /v2/amicited/public-articles/{public_share_id} | Get Amicited Public Article|

# **getAmicitedPublicArticle**
> AmICitedPublicArticleResponse getAmicitedPublicArticle()

Public, unauthenticated read of a shared article.  The opaque ``public_share_id`` is the sole trust boundary. If it does not match a shared article, the response is a ``302`` to the FlowHunt marketing site (per the spec on issue #6584). With ``?format=markdown`` the response is the raw Markdown body as ``text/markdown``; otherwise a JSON view is returned.

### Example

```typescript
import {
    AmICitedPublicArticlesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedPublicArticlesApi(configuration);

let publicShareId: string; // (default to undefined)
let format: string; //Optional response format — \'markdown\' returns the raw Markdown body as text/markdown; \'html\' returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned. (optional) (default to '')

const { status, data } = await apiInstance.getAmicitedPublicArticle(
    publicShareId,
    format
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **publicShareId** | [**string**] |  | defaults to undefined|
| **format** | [**string**] | Optional response format — \&#39;markdown\&#39; returns the raw Markdown body as text/markdown; \&#39;html\&#39; returns the rendered, sanitized body as a text/html fragment; otherwise JSON is returned. | (optional) defaults to ''|


### Return type

**AmICitedPublicArticleResponse**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, text/markdown, text/html


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**302** | Article is not publicly shared |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

