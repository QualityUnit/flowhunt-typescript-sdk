# ShopifyApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**contentUpdated**](#contentupdated) | **POST** /v2/integrations/shopify/webhooks/content | Content Updated|
|[**customerDataRequest**](#customerdatarequest) | **POST** /v2/integrations/shopify/webhooks/customers/data_request | Customer Data Request|
|[**customerRedact**](#customerredact) | **POST** /v2/integrations/shopify/webhooks/customers/redact | Customer Redact|
|[**getShopify**](#getshopify) | **GET** /v2/integrations/shopify/ | Get Shopify|
|[**shopRedact**](#shopredact) | **POST** /v2/integrations/shopify/webhooks/shop/redact | Shop Redact|

# **contentUpdated**
> any contentUpdated(contentUpdatePayload)

Queue a re-apply for a product, collection, page or article that changed.  An unknown topic is acknowledged and dropped rather than refused, so a subscription added on the Shopify side ahead of a deploy does not pile up retries.

### Example

```typescript
import {
    ShopifyApi,
    Configuration,
    ContentUpdatePayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ShopifyApi(configuration);

let contentUpdatePayload: ContentUpdatePayload; //
let xShopifyTopic: string; // (optional) (default to '')
let xShopifyShopDomain: string; // (optional) (default to '')
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.contentUpdated(
    contentUpdatePayload,
    xShopifyTopic,
    xShopifyShopDomain,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **contentUpdatePayload** | **ContentUpdatePayload**|  | |
| **xShopifyTopic** | [**string**] |  | (optional) defaults to ''|
| **xShopifyShopDomain** | [**string**] |  | (optional) defaults to ''|
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customerDataRequest**
> any customerDataRequest(customerDataRequestPayload)

Handle a ``customers/data_request`` webhook from Shopify.  Called when a shopper asks the store owner for the data an app holds on them.

### Example

```typescript
import {
    ShopifyApi,
    Configuration,
    CustomerDataRequestPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ShopifyApi(configuration);

let customerDataRequestPayload: CustomerDataRequestPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.customerDataRequest(
    customerDataRequestPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customerDataRequestPayload** | **CustomerDataRequestPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **customerRedact**
> any customerRedact(customerRedactPayload)

Handle a ``customers/redact`` webhook from Shopify.  Called when a shopper asks for their data to be erased.

### Example

```typescript
import {
    ShopifyApi,
    Configuration,
    CustomerRedactPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ShopifyApi(configuration);

let customerRedactPayload: CustomerRedactPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.customerRedact(
    customerRedactPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **customerRedactPayload** | **CustomerRedactPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **getShopify**
> ShopifyIntegrationResponse getShopify()


### Example

```typescript
import {
    ShopifyApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ShopifyApi(configuration);

let workspaceId: string; // (default to undefined)

const { status, data } = await apiInstance.getShopify(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] |  | defaults to undefined|


### Return type

**ShopifyIntegrationResponse**

### Authorization

[HTTPBearer](../README.md#HTTPBearer)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **shopRedact**
> any shopRedact(shopRedactPayload)

Handle a ``shop/redact`` webhook from Shopify.  Sent 48 hours after a store owner uninstalls the app.

### Example

```typescript
import {
    ShopifyApi,
    Configuration,
    ShopRedactPayload
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new ShopifyApi(configuration);

let shopRedactPayload: ShopRedactPayload; //
let xShopifyHmacSha256: string; // (optional) (default to undefined)

const { status, data } = await apiInstance.shopRedact(
    shopRedactPayload,
    xShopifyHmacSha256
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **shopRedactPayload** | **ShopRedactPayload**|  | |
| **xShopifyHmacSha256** | [**string**] |  | (optional) defaults to undefined|


### Return type

**any**

### Authorization

No authorization required

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json


### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
|**200** | Successful Response |  -  |
|**422** | Validation Error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

