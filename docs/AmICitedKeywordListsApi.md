# AmICitedKeywordListsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**addKeywordsToList**](#addkeywordstolist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords | Add Keywords To List|
|[**createKeywordList**](#createkeywordlist) | **POST** /v2/amicited/keyword-lists | Create Keyword List|
|[**deleteKeywordList**](#deletekeywordlist) | **DELETE** /v2/amicited/keyword-lists/{list_id} | Delete Keyword List|
|[**getKeywordList**](#getkeywordlist) | **GET** /v2/amicited/keyword-lists/{list_id} | Get Keyword List|
|[**listKeywordLists**](#listkeywordlists) | **GET** /v2/amicited/keyword-lists | List Keyword Lists|
|[**removeKeywordsFromList**](#removekeywordsfromlist) | **POST** /v2/amicited/keyword-lists/{list_id}/keywords/remove | Remove Keywords From List|
|[**updateKeywordList**](#updatekeywordlist) | **PATCH** /v2/amicited/keyword-lists/{list_id} | Update Keyword List|

# **addKeywordsToList**
> KeywordListDetailResponse addKeywordsToList(keywordListAddRequest)

Add researched keywords to a list, up to 1000 in total.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration,
    KeywordListAddRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let listId: string; // (default to undefined)
let keywordListAddRequest: KeywordListAddRequest; //

const { status, data } = await apiInstance.addKeywordsToList(
    listId,
    keywordListAddRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordListAddRequest** | **KeywordListAddRequest**|  | |
| **listId** | [**string**] |  | defaults to undefined|


### Return type

**KeywordListDetailResponse**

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

# **createKeywordList**
> KeywordListDetailResponse createKeywordList(keywordListCreateRequest)

Save a new list, private unless shared, with optional keywords.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration,
    KeywordListCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let keywordListCreateRequest: KeywordListCreateRequest; //

const { status, data } = await apiInstance.createKeywordList(
    keywordListCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordListCreateRequest** | **KeywordListCreateRequest**|  | |


### Return type

**KeywordListDetailResponse**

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

# **deleteKeywordList**
> deleteKeywordList()

Delete a list with its keywords.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let listId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteKeywordList(
    listId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **listId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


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
|**204** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getKeywordList**
> KeywordListDetailResponse getKeywordList()

Return one list with its keywords.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let listId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.getKeywordList(
    listId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **listId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|


### Return type

**KeywordListDetailResponse**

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

# **listKeywordLists**
> KeywordListsResponse listKeywordLists()

Return the shared lists and the caller\'s own on the domain.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; // (default to undefined)

const { status, data } = await apiInstance.listKeywordLists(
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

**KeywordListsResponse**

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

# **removeKeywordsFromList**
> KeywordListDetailResponse removeKeywordsFromList(keywordListRemoveRequest)

Remove keywords from a list.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration,
    KeywordListRemoveRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let listId: string; // (default to undefined)
let keywordListRemoveRequest: KeywordListRemoveRequest; //

const { status, data } = await apiInstance.removeKeywordsFromList(
    listId,
    keywordListRemoveRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordListRemoveRequest** | **KeywordListRemoveRequest**|  | |
| **listId** | [**string**] |  | defaults to undefined|


### Return type

**KeywordListDetailResponse**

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

# **updateKeywordList**
> KeywordListSummaryResponse updateKeywordList(keywordListUpdateRequest)

Rename, star or (creator only) share a list; a star shows for everyone.

### Example

```typescript
import {
    AmICitedKeywordListsApi,
    Configuration,
    KeywordListUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedKeywordListsApi(configuration);

let listId: string; // (default to undefined)
let keywordListUpdateRequest: KeywordListUpdateRequest; //

const { status, data } = await apiInstance.updateKeywordList(
    listId,
    keywordListUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **keywordListUpdateRequest** | **KeywordListUpdateRequest**|  | |
| **listId** | [**string**] |  | defaults to undefined|


### Return type

**KeywordListSummaryResponse**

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

