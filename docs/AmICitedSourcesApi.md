# AmICitedSourcesApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**listAmicitedSources**](#listamicitedsources) | **GET** /v2/amicited/sources | List Amicited Sources|
|[**listTopCitedDomains**](#listtopciteddomains) | **GET** /v2/amicited/sources/top-domains | List Top Cited Domains|
|[**searchCitedHosts**](#searchcitedhosts) | **GET** /v2/amicited/sources/hosts | Search Cited Hosts|

# **listAmicitedSources**
> AmICitedSourceListResponse listAmicitedSources()

List the workspace\'s AmICited sources, optionally searching them.

### Example

```typescript
import {
    AmICitedSourcesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSourcesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Filter by AmICited domain (optional) (default to undefined)
let promptId: string; //Filter by prompt (optional) (default to undefined)
let limit: number; // (optional) (default to 100)
let offset: number; // (optional) (default to 0)
let urlPath: string; //Search for citations whose URL path starts with this prefix, e.g. \'/blog/\'. Requires domain_id. A leading slash is optional. (optional) (default to undefined)
let domainName: string; //Filter to citations of this host, e.g. \'example.com\'. Requires domain_id. A full URL or a \'www.\' host is normalized to the host. (optional) (default to undefined)

const { status, data } = await apiInstance.listAmicitedSources(
    workspaceId,
    domainId,
    promptId,
    limit,
    offset,
    urlPath,
    domainName
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Filter by AmICited domain | (optional) defaults to undefined|
| **promptId** | [**string**] | Filter by prompt | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 100|
| **offset** | [**number**] |  | (optional) defaults to 0|
| **urlPath** | [**string**] | Search for citations whose URL path starts with this prefix, e.g. \&#39;/blog/\&#39;. Requires domain_id. A leading slash is optional. | (optional) defaults to undefined|
| **domainName** | [**string**] | Filter to citations of this host, e.g. \&#39;example.com\&#39;. Requires domain_id. A full URL or a \&#39;www.\&#39; host is normalized to the host. | (optional) defaults to undefined|


### Return type

**AmICitedSourceListResponse**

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

# **listTopCitedDomains**
> AmICitedTopDomainsResponse listTopCitedDomains()

List the top cited domains across AmICited sources.

### Example

```typescript
import {
    AmICitedSourcesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSourcesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Filter by AmICited domain (optional) (default to undefined)
let limit: number; // (optional) (default to 20)

const { status, data } = await apiInstance.listTopCitedDomains(
    workspaceId,
    domainId,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Filter by AmICited domain | (optional) defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 20|


### Return type

**AmICitedTopDomainsResponse**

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

# **searchCitedHosts**
> AmICitedCitedHostsResponse searchCitedHosts()

Find hosts cited for a domain in the last 90 days, most cited first.  Searches a cached host list rather than the warehouse, so a search box can call it on every pause in typing.

### Example

```typescript
import {
    AmICitedSourcesApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedSourcesApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //AmICited domain the hosts were cited for (default to undefined)
let q: string; //Text a cited host must contain (case-insensitive). (default to undefined)
let limit: number; // (optional) (default to 5)

const { status, data } = await apiInstance.searchCitedHosts(
    workspaceId,
    domainId,
    q,
    limit
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | AmICited domain the hosts were cited for | defaults to undefined|
| **q** | [**string**] | Text a cited host must contain (case-insensitive). | defaults to undefined|
| **limit** | [**number**] |  | (optional) defaults to 5|


### Return type

**AmICitedCitedHostsResponse**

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

