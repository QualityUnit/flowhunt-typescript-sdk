# AmICitedTagsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createAmicitedTag**](#createamicitedtag) | **POST** /v2/amicited/tags | Create Amicited Tag|
|[**deleteAmicitedTag**](#deleteamicitedtag) | **DELETE** /v2/amicited/tags/{tag_id} | Delete Amicited Tag|
|[**listAmicitedTags**](#listamicitedtags) | **GET** /v2/amicited/tags | List Amicited Tags|
|[**updateAmicitedTag**](#updateamicitedtag) | **PUT** /v2/amicited/tags/{tag_id} | Update Amicited Tag|

# **createAmicitedTag**
> AmICitedTagResponse createAmicitedTag(amICitedTagCreateRequest)

Create a new AmICited tag.

### Example

```typescript
import {
    AmICitedTagsApi,
    Configuration,
    AmICitedTagCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedTagsApi(configuration);

let workspaceId: string; // (default to undefined)
let amICitedTagCreateRequest: AmICitedTagCreateRequest; //

const { status, data } = await apiInstance.createAmicitedTag(
    workspaceId,
    amICitedTagCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedTagCreateRequest** | **AmICitedTagCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedTagResponse**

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

# **deleteAmicitedTag**
> Completed deleteAmicitedTag()

Delete an AmICited tag.

### Example

```typescript
import {
    AmICitedTagsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedTagsApi(configuration);

let tagId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedTag(
    tagId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **tagId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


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

# **listAmicitedTags**
> Array<AmICitedTagResponse> listAmicitedTags()

List all AmICited tags for the given workspace + domain.

### Example

```typescript
import {
    AmICitedTagsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedTagsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainHash: string; //AmICitedDomain hash to filter tags by. (default to undefined)

const { status, data } = await apiInstance.listAmicitedTags(
    workspaceId,
    domainHash
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainHash** | [**string**] | AmICitedDomain hash to filter tags by. | defaults to undefined|


### Return type

**Array<AmICitedTagResponse>**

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

# **updateAmicitedTag**
> AmICitedTagResponse updateAmicitedTag(amICitedTagUpdateRequest)

Update an AmICited tag.

### Example

```typescript
import {
    AmICitedTagsApi,
    Configuration,
    AmICitedTagUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedTagsApi(configuration);

let tagId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedTagUpdateRequest: AmICitedTagUpdateRequest; //

const { status, data } = await apiInstance.updateAmicitedTag(
    tagId,
    workspaceId,
    amICitedTagUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedTagUpdateRequest** | **AmICitedTagUpdateRequest**|  | |
| **tagId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedTagResponse**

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

