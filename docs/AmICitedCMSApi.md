# AmICitedCMSApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createCmsContent**](#createcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content | Create Cms Content|
|[**getCmsConnection**](#getcmsconnection) | **GET** /v2/amicited/cms/domains/{domain_id}/connection | Get Cms Connection|
|[**getCmsContent**](#getcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/get | Get Cms Content|
|[**listCmsContent**](#listcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/search | List Cms Content|
|[**listCmsPostTypes**](#listcmsposttypes) | **GET** /v2/amicited/cms/domains/{domain_id}/post-types | List Cms Post Types|
|[**listCmsTaxonomyTerms**](#listcmstaxonomyterms) | **POST** /v2/amicited/cms/domains/{domain_id}/taxonomy-terms | List Cms Taxonomy Terms|
|[**publishCmsContent**](#publishcmscontent) | **POST** /v2/amicited/cms/domains/{domain_id}/content/{external_id}/publish | Publish Cms Content|
|[**setCmsSource**](#setcmssource) | **PUT** /v2/amicited/cms/domains/{domain_id}/source | Set Cms Source|

# **createCmsContent**
> CmsWriteResponse createCmsContent(cmsContentCreateRequest)

Create a page or post in the domain\'s CMS, as a draft by default.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration,
    CmsContentCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cmsContentCreateRequest: CmsContentCreateRequest; //

const { status, data } = await apiInstance.createCmsContent(
    domainId,
    workspaceId,
    cmsContentCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cmsContentCreateRequest** | **CmsContentCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CmsWriteResponse**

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

# **getCmsConnection**
> CmsConnectionResponse getCmsConnection()

Return which CMS the domain is connected to.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getCmsConnection(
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

**CmsConnectionResponse**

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

# **getCmsContent**
> CmsContentResponse getCmsContent(cmsContentGetRequest)

Return one item with its raw markup.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration,
    CmsContentGetRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cmsContentGetRequest: CmsContentGetRequest; //

const { status, data } = await apiInstance.getCmsContent(
    domainId,
    workspaceId,
    cmsContentGetRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cmsContentGetRequest** | **CmsContentGetRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CmsContentResponse**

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

# **listCmsContent**
> CmsContentPageResponse listCmsContent(cmsContentListRequest)

Return one page of content ids of a type.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration,
    CmsContentListRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cmsContentListRequest: CmsContentListRequest; //

const { status, data } = await apiInstance.listCmsContent(
    domainId,
    workspaceId,
    cmsContentListRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cmsContentListRequest** | **CmsContentListRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CmsContentPageResponse**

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

# **listCmsPostTypes**
> Array<CmsPostTypeResponse> listCmsPostTypes()

Return the content types the CMS stores.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listCmsPostTypes(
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

**Array<CmsPostTypeResponse>**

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

# **listCmsTaxonomyTerms**
> Array<CmsTaxonomyTermResponse> listCmsTaxonomyTerms(cmsTaxonomyTermsRequest)

Return the terms of one taxonomy.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration,
    CmsTaxonomyTermsRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cmsTaxonomyTermsRequest: CmsTaxonomyTermsRequest; //

const { status, data } = await apiInstance.listCmsTaxonomyTerms(
    domainId,
    workspaceId,
    cmsTaxonomyTermsRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cmsTaxonomyTermsRequest** | **CmsTaxonomyTermsRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**Array<CmsTaxonomyTermResponse>**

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

# **publishCmsContent**
> CmsWriteResponse publishCmsContent()

Publish a draft that exists in the domain\'s CMS.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let externalId: string; // (default to undefined)
let postType: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.publishCmsContent(
    domainId,
    externalId,
    postType,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **externalId** | [**string**] |  | defaults to undefined|
| **postType** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CmsWriteResponse**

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

# **setCmsSource**
> CmsConnectionResponse setCmsSource(cmsSourceUpdateRequest)

Choose, change or clear the domain\'s one CMS.

### Example

```typescript
import {
    AmICitedCMSApi,
    Configuration,
    CmsSourceUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCMSApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let cmsSourceUpdateRequest: CmsSourceUpdateRequest; //

const { status, data } = await apiInstance.setCmsSource(
    domainId,
    workspaceId,
    cmsSourceUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **cmsSourceUpdateRequest** | **CmsSourceUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**CmsConnectionResponse**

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

