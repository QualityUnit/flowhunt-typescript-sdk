# AmICitedBrandBookApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**createBrandBookSection**](#createbrandbooksection) | **POST** /v2/amicited/brand-book/sections | Create Brand Book Section|
|[**deleteBrandBookSection**](#deletebrandbooksection) | **DELETE** /v2/amicited/brand-book/sections/{section_id} | Delete Brand Book Section|
|[**getBrandBook**](#getbrandbook) | **GET** /v2/amicited/brand-book | Get Brand Book|
|[**getBrandBookSection**](#getbrandbooksection) | **GET** /v2/amicited/brand-book/sections/{section_id} | Get Brand Book Section|
|[**getBrandBookSectionVersion**](#getbrandbooksectionversion) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id} | Get Brand Book Section Version|
|[**getBrandBookSkill**](#getbrandbookskill) | **GET** /v2/amicited/brand-book/skill | Get Brand Book Skill|
|[**listBrandBookSectionVersions**](#listbrandbooksectionversions) | **GET** /v2/amicited/brand-book/sections/{section_id}/versions | List Brand Book Section Versions|
|[**restoreBrandBookSectionVersion**](#restorebrandbooksectionversion) | **POST** /v2/amicited/brand-book/sections/{section_id}/versions/{version_id}/restore | Restore Brand Book Section Version|
|[**saveBrandBookSource**](#savebrandbooksource) | **POST** /v2/amicited/brand-book/source | Save Brand Book Source|
|[**updateBrandBookSection**](#updatebrandbooksection) | **PATCH** /v2/amicited/brand-book/sections/{section_id} | Update Brand Book Section|

# **createBrandBookSection**
> BrandBookSection createBrandBookSection(brandBookSectionCreateRequest)

Create a Brand Book section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration,
    BrandBookSectionCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let brandBookSectionCreateRequest: BrandBookSectionCreateRequest; //

const { status, data } = await apiInstance.createBrandBookSection(
    workspaceId,
    brandBookSectionCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **brandBookSectionCreateRequest** | **BrandBookSectionCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookSection**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**201** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **deleteBrandBookSection**
> deleteBrandBookSection()

Delete a Brand Book section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteBrandBookSection(
    sectionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sectionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **getBrandBook**
> BrandBookResponse getBrandBook()

Return a domain\'s Brand Book sections and completeness.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBrandBook(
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

**BrandBookResponse**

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

# **getBrandBookSection**
> BrandBookSection getBrandBookSection()

Get one Brand Book section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBrandBookSection(
    sectionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sectionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookSection**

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

# **getBrandBookSectionVersion**
> BrandBookSectionVersion getBrandBookSectionVersion()

Get one saved version of a Brand Book section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let versionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBrandBookSectionVersion(
    sectionId,
    versionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sectionId** | [**string**] |  | defaults to undefined|
| **versionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookSectionVersion**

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

# **getBrandBookSkill**
> BrandBookSkillResponse getBrandBookSkill()

Return the rendered skill text agents read for this domain.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getBrandBookSkill(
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

**BrandBookSkillResponse**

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

# **listBrandBookSectionVersions**
> BrandBookVersionsResponse listBrandBookSectionVersions()

List the saved versions of a Brand Book section, newest first.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listBrandBookSectionVersions(
    sectionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sectionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookVersionsResponse**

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

# **restoreBrandBookSectionVersion**
> BrandBookSection restoreBrandBookSectionVersion()

Make an older version the section\'s title, description and body again.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let versionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.restoreBrandBookSectionVersion(
    sectionId,
    versionId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **sectionId** | [**string**] |  | defaults to undefined|
| **versionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookSection**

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

# **saveBrandBookSource**
> BrandBookSourceResponse saveBrandBookSource()

Save the brand\'s own material as the domain\'s `brand-source` section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Domain scope (default to undefined)
let file: File; // (optional) (default to undefined)
let text: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.saveBrandBookSource(
    workspaceId,
    domainId,
    file,
    text
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Domain scope | defaults to undefined|
| **file** | [**File**] |  | (optional) defaults to undefined|
| **text** | [**string**] |  | (optional) defaults to undefined|


### Return type

**BrandBookSourceResponse**

### Authorization

[APIKeyHeader](../README.md#APIKeyHeader), [HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **updateBrandBookSection**
> BrandBookSection updateBrandBookSection(brandBookSectionUpdateRequest)

Update the supplied fields of a Brand Book section.

### Example

```typescript
import {
    AmICitedBrandBookApi,
    Configuration,
    BrandBookSectionUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedBrandBookApi(configuration);

let sectionId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let brandBookSectionUpdateRequest: BrandBookSectionUpdateRequest; //

const { status, data } = await apiInstance.updateBrandBookSection(
    sectionId,
    domainId,
    workspaceId,
    brandBookSectionUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **brandBookSectionUpdateRequest** | **BrandBookSectionUpdateRequest**|  | |
| **sectionId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**BrandBookSection**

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

