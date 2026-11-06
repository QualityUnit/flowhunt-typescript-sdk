# AmICitedCompetitorsApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**bulkCreateAmicitedCompetitors**](#bulkcreateamicitedcompetitors) | **POST** /v2/amicited/competitors/bulk | Bulk Create Amicited Competitors|
|[**createAmicitedBrandOverride**](#createamicitedbrandoverride) | **POST** /v2/amicited/domains/{domain_id}/brand-overrides | Create Amicited Brand Override|
|[**createAmicitedCompetitor**](#createamicitedcompetitor) | **POST** /v2/amicited/competitors/create | Create Amicited Competitor|
|[**deleteAmicitedBrandOverride**](#deleteamicitedbrandoverride) | **DELETE** /v2/amicited/domains/{domain_id}/brand-overrides/{override_id} | Delete Amicited Brand Override|
|[**deleteAmicitedCompetitor**](#deleteamicitedcompetitor) | **DELETE** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Delete Amicited Competitor|
|[**listAmicitedBrandOverrides**](#listamicitedbrandoverrides) | **GET** /v2/amicited/domains/{domain_id}/brand-overrides | List Amicited Brand Overrides|
|[**listAmicitedCompetitorCandidates**](#listamicitedcompetitorcandidates) | **GET** /v2/amicited/competitors/candidates | List Amicited Competitor Candidates|
|[**listAmicitedCompetitors**](#listamicitedcompetitors) | **GET** /v2/amicited/competitors | List Amicited Competitors|
|[**updateAmicitedCompetitor**](#updateamicitedcompetitor) | **PUT** /v2/amicited/domains/{domain_id}/competitors/{competitor_id} | Update Amicited Competitor|

# **bulkCreateAmicitedCompetitors**
> Array<AmICitedCompetitorResponse> bulkCreateAmicitedCompetitors(amICitedCompetitorBulkCreateRequest)

Bulk-create AmICited competitors for a domain.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration,
    AmICitedCompetitorBulkCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain to add competitors to (default to undefined)
let amICitedCompetitorBulkCreateRequest: AmICitedCompetitorBulkCreateRequest; //

const { status, data } = await apiInstance.bulkCreateAmicitedCompetitors(
    workspaceId,
    domainId,
    amICitedCompetitorBulkCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedCompetitorBulkCreateRequest** | **AmICitedCompetitorBulkCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to add competitors to | defaults to undefined|


### Return type

**Array<AmICitedCompetitorResponse>**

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

# **createAmicitedBrandOverride**
> AmICitedBrandOverrideResponse createAmicitedBrandOverride(amICitedBrandOverrideCreateRequest)

Merge a brand into another, or never suggest it as a competitor.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration,
    AmICitedBrandOverrideCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedBrandOverrideCreateRequest: AmICitedBrandOverrideCreateRequest; //

const { status, data } = await apiInstance.createAmicitedBrandOverride(
    domainId,
    workspaceId,
    amICitedBrandOverrideCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedBrandOverrideCreateRequest** | **AmICitedBrandOverrideCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedBrandOverrideResponse**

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

# **createAmicitedCompetitor**
> AmICitedCompetitorResponse createAmicitedCompetitor(amICitedCompetitorCreateRequest)

Create an AmICited competitor for a domain.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration,
    AmICitedCompetitorCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain to add the competitor to (default to undefined)
let amICitedCompetitorCreateRequest: AmICitedCompetitorCreateRequest; //

const { status, data } = await apiInstance.createAmicitedCompetitor(
    workspaceId,
    domainId,
    amICitedCompetitorCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedCompetitorCreateRequest** | **AmICitedCompetitorCreateRequest**|  | |
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to add the competitor to | defaults to undefined|


### Return type

**AmICitedCompetitorResponse**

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

# **deleteAmicitedBrandOverride**
> Completed deleteAmicitedBrandOverride()

Undo a merge or hide.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let domainId: string; // (default to undefined)
let overrideId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedBrandOverride(
    domainId,
    overrideId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **overrideId** | [**string**] |  | defaults to undefined|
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

# **deleteAmicitedCompetitor**
> Completed deleteAmicitedCompetitor()

Delete an AmICited competitor.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let competitorId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.deleteAmicitedCompetitor(
    competitorId,
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **competitorId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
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

# **listAmicitedBrandOverrides**
> AmICitedBrandOverrideListResponse listAmicitedBrandOverrides()

List the domain\'s merged and hidden brands.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.listAmicitedBrandOverrides(
    domainId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedBrandOverrideListResponse**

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

# **listAmicitedCompetitorCandidates**
> AmICitedCompetitorCandidatesResponse listAmicitedCompetitorCandidates()

Untracked brands AI answers name beside this domain or its tracked competitors, strongest first (a co-cited answer counts twice), with their prompts and engines (#9844).

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain to find rivals for (default to undefined)
let days: number; //Window size ending today (UTC). (optional) (default to 30)
let startDate: string; //First day of a custom range (UTC). With end_date, overrides days. (optional) (default to undefined)
let endDate: string; //Last day of a custom range, inclusive (UTC). (optional) (default to undefined)
let provider: string; //Restrict to one AI provider. Omit for all providers. (optional) (default to undefined)
let country: string; //Restrict to one tracking country (ISO alpha-2). (optional) (default to undefined)

const { status, data } = await apiInstance.listAmicitedCompetitorCandidates(
    workspaceId,
    domainId,
    days,
    startDate,
    endDate,
    provider,
    country
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to find rivals for | defaults to undefined|
| **days** | [**number**] | Window size ending today (UTC). | (optional) defaults to 30|
| **startDate** | [**string**] | First day of a custom range (UTC). With end_date, overrides days. | (optional) defaults to undefined|
| **endDate** | [**string**] | Last day of a custom range, inclusive (UTC). | (optional) defaults to undefined|
| **provider** | [**string**] | Restrict to one AI provider. Omit for all providers. | (optional) defaults to undefined|
| **country** | [**string**] | Restrict to one tracking country (ISO alpha-2). | (optional) defaults to undefined|


### Return type

**AmICitedCompetitorCandidatesResponse**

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

# **listAmicitedCompetitors**
> AmICitedCompetitorListResponse listAmicitedCompetitors()

List the AmICited competitors for a domain.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let workspaceId: string; // (default to undefined)
let domainId: string; //AmICited domain to list competitors for (default to undefined)

const { status, data } = await apiInstance.listAmicitedCompetitors(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] | AmICited domain to list competitors for | defaults to undefined|


### Return type

**AmICitedCompetitorListResponse**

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

# **updateAmicitedCompetitor**
> AmICitedCompetitorResponse updateAmicitedCompetitor(amICitedCompetitorUpdateRequest)

Update an AmICited competitor.

### Example

```typescript
import {
    AmICitedCompetitorsApi,
    Configuration,
    AmICitedCompetitorUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedCompetitorsApi(configuration);

let competitorId: string; // (default to undefined)
let domainId: string; // (default to undefined)
let workspaceId: string; // (default to undefined)
let amICitedCompetitorUpdateRequest: AmICitedCompetitorUpdateRequest; //

const { status, data } = await apiInstance.updateAmicitedCompetitor(
    competitorId,
    domainId,
    workspaceId,
    amICitedCompetitorUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **amICitedCompetitorUpdateRequest** | **AmICitedCompetitorUpdateRequest**|  | |
| **competitorId** | [**string**] |  | defaults to undefined|
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**AmICitedCompetitorResponse**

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

