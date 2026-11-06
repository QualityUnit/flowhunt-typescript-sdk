# WellKnownApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**aistudioProtectedResourceMetadata**](#aistudioprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/aistudio | Aistudio Protected Resource Metadata|
|[**amicitedProtectedResourceMetadata**](#amicitedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited/{workspace_id} | Amicited Protected Resource Metadata|
|[**amicitedSharedProtectedResourceMetadata**](#amicitedsharedprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/amicited | Amicited Shared Protected Resource Metadata|
|[**marketingProtectedResourceMetadata**](#marketingprotectedresourcemetadata) | **GET** /.well-known/oauth-protected-resource/mcp/marketing | Marketing Protected Resource Metadata|
|[**oauthAuthorizationServerMetadata**](#oauthauthorizationservermetadata) | **GET** /.well-known/oauth-authorization-server | Oauth Authorization Server Metadata|
|[**openaiAppsChallenge**](#openaiappschallenge) | **GET** /.well-known/openai-apps-challenge | Openai Apps Challenge|
|[**openidConfiguration**](#openidconfiguration) | **GET** /.well-known/openid-configuration | Openid Configuration|

# **aistudioProtectedResourceMetadata**
> { [key: string]: any; } aistudioProtectedResourceMetadata()

RFC 9728 metadata for the AI Studio MCP endpoint.  The resource names no workspace; the user picks one on the consent screen and the token carries it.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.aistudioProtectedResourceMetadata();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **amicitedProtectedResourceMetadata**
> { [key: string]: any; } amicitedProtectedResourceMetadata()

RFC 9728 metadata for one workspace\'s AmICited MCP endpoint.  Built entirely from the path parameter with no repository call, so the response is identical for a real and an imaginary workspace and cannot be used to enumerate which ones exist.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.amicitedProtectedResourceMetadata(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **amicitedSharedProtectedResourceMetadata**
> { [key: string]: any; } amicitedSharedProtectedResourceMetadata()

RFC 9728 metadata for the shared AmICited MCP endpoint.  The resource names no workspace; the user picks one on the consent screen and the token carries it.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.amicitedSharedProtectedResourceMetadata();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **marketingProtectedResourceMetadata**
> { [key: string]: any; } marketingProtectedResourceMetadata()

RFC 9728 metadata for the canonical Marketing MCP endpoint.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.marketingProtectedResourceMetadata();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **oauthAuthorizationServerMetadata**
> { [key: string]: any; } oauthAuthorizationServerMetadata()

RFC 8414 metadata for FlowHunt\'s OAuth 2.1 authorization server.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.oauthAuthorizationServerMetadata();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **openaiAppsChallenge**
> string openaiAppsChallenge()

Return the configured OpenAI domain-verification challenge token.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.openaiAppsChallenge();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**string**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **openidConfiguration**
> { [key: string]: any; } openidConfiguration()

The same document under its OpenID Connect Discovery name.  The MCP specification requires a server to publish at least one of the two locations but requires *clients* to support both, and real clients differ in which they try first. Serving one document from both paths costs a route and removes a class of \"works in Claude, not in ChatGPT\" failures.

### Example

```typescript
import {
    WellKnownApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new WellKnownApi(configuration);

const { status, data } = await apiInstance.openidConfiguration();
```

### Parameters
This endpoint does not have any parameters.


### Return type

**{ [key: string]: any; }**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

