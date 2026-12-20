# AmICitedLinkExchangeApi

All URIs are relative to *https://api.flowhunt.io*

|Method | HTTP request | Description|
|------------- | ------------- | -------------|
|[**analyseLinkOfferSource**](#analyselinkoffersource) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/analyse-source | Analyse Link Offer Source|
|[**appendLinkPartnerDomains**](#appendlinkpartnerdomains) | **POST** /v2/amicited/link-partners/{partner_id}/offered-domains | Append Link Partner Domains|
|[**appendLinkPublicProfileDomains**](#appendlinkpublicprofiledomains) | **POST** /v2/amicited/link-partners/public-profile/offered-domains | Append Link Public Profile Domains|
|[**createFirstLinkTarget**](#createfirstlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets/first | Create First Link Target|
|[**createLinkPartner**](#createlinkpartner) | **POST** /v2/amicited/link-partners | Create Link Partner|
|[**createLinkPublicProfile**](#createlinkpublicprofile) | **POST** /v2/amicited/link-partners/public-profile | Create Link Public Profile|
|[**createLinkTarget**](#createlinktarget) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/targets | Create Link Target|
|[**deleteLinkPartner**](#deletelinkpartner) | **DELETE** /v2/amicited/link-partners/{partner_id} | Delete Link Partner|
|[**deleteLinkPartnerDomain**](#deletelinkpartnerdomain) | **DELETE** /v2/amicited/link-partners/{partner_id}/offered-domains/{domain} | Delete Link Partner Domain|
|[**deleteLinkPublicProfile**](#deletelinkpublicprofile) | **DELETE** /v2/amicited/link-partners/public-profile | Delete Link Public Profile|
|[**deleteLinkTarget**](#deletelinktarget) | **DELETE** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Delete Link Target|
|[**evaluateLinkOffer**](#evaluatelinkoffer) | **POST** /v2/amicited/domains/{domain_id}/link-exchange/offers/evaluate | Evaluate Link Offer|
|[**getLinkPartner**](#getlinkpartner) | **GET** /v2/amicited/link-partners/{partner_id} | Get Link Partner|
|[**getLinkPublicProfile**](#getlinkpublicprofile) | **GET** /v2/amicited/link-partners/public-profile | Get Link Public Profile|
|[**getLinkTargetAnchorMix**](#getlinktargetanchormix) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/anchors | Get Link Target Anchor Mix|
|[**getLinkTargetImpact**](#getlinktargetimpact) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id}/impact | Get Link Target Impact|
|[**listLinkPartnerPriceCurrencies**](#listlinkpartnerpricecurrencies) | **GET** /v2/amicited/link-partners/currencies | List Link Partner Price Currencies|
|[**listLinkPartners**](#listlinkpartners) | **GET** /v2/amicited/link-partners | List Link Partners|
|[**listLinkTargets**](#listlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/targets | List Link Targets|
|[**suggestLinkTargets**](#suggestlinktargets) | **GET** /v2/amicited/domains/{domain_id}/link-exchange/target-candidates | Suggest Link Targets|
|[**updateLinkPartner**](#updatelinkpartner) | **PATCH** /v2/amicited/link-partners/{partner_id} | Update Link Partner|
|[**updateLinkPublicProfile**](#updatelinkpublicprofile) | **PATCH** /v2/amicited/link-partners/public-profile | Update Link Public Profile|
|[**updateLinkTarget**](#updatelinktarget) | **PATCH** /v2/amicited/domains/{domain_id}/link-exchange/targets/{target_id} | Update Link Target|

# **analyseLinkOfferSource**
> LinkOfferAnalysisResponse analyseLinkOfferSource(linkOfferRequest)

Look up the offered page\'s ranking; costs credits unless cached.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkOfferRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkOfferRequest: LinkOfferRequest; //

const { status, data } = await apiInstance.analyseLinkOfferSource(
    domainId,
    workspaceId,
    linkOfferRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkOfferRequest** | **LinkOfferRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkOfferAnalysisResponse**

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

# **appendLinkPartnerDomains**
> LinkPartnerSchema appendLinkPartnerDomains(linkPartnerDomainsAppendRequest)

Append offered domains without replacing the partner\'s existing list.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPartnerDomainsAppendRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let partnerId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkPartnerDomainsAppendRequest: LinkPartnerDomainsAppendRequest; //

const { status, data } = await apiInstance.appendLinkPartnerDomains(
    partnerId,
    workspaceId,
    linkPartnerDomainsAppendRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPartnerDomainsAppendRequest** | **LinkPartnerDomainsAppendRequest**|  | |
| **partnerId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **appendLinkPublicProfileDomains**
> LinkPartnerSchema appendLinkPublicProfileDomains(linkPartnerDomainsAppendRequest)

Append domains to your public profile\'s offer.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPartnerDomainsAppendRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let linkPartnerDomainsAppendRequest: LinkPartnerDomainsAppendRequest; //

const { status, data } = await apiInstance.appendLinkPublicProfileDomains(
    workspaceId,
    linkPartnerDomainsAppendRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPartnerDomainsAppendRequest** | **LinkPartnerDomainsAppendRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **createFirstLinkTarget**
> LinkTargetSchema createFirstLinkTarget(linkTargetCreateRequest)


### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkTargetCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkTargetCreateRequest: LinkTargetCreateRequest; //

const { status, data } = await apiInstance.createFirstLinkTarget(
    domainId,
    workspaceId,
    linkTargetCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkTargetCreateRequest** | **LinkTargetCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkTargetSchema**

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

# **createLinkPartner**
> LinkPartnerSchema createLinkPartner(linkPartnerCreateRequest)

Add a link partner.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPartnerCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let linkPartnerCreateRequest: LinkPartnerCreateRequest; //

const { status, data } = await apiInstance.createLinkPartner(
    workspaceId,
    linkPartnerCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPartnerCreateRequest** | **LinkPartnerCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **createLinkPublicProfile**
> LinkPartnerSchema createLinkPublicProfile(linkPublicProfileCreateRequest)

Create your public profile, which every AmICited user can see.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPublicProfileCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let linkPublicProfileCreateRequest: LinkPublicProfileCreateRequest; //

const { status, data } = await apiInstance.createLinkPublicProfile(
    workspaceId,
    linkPublicProfileCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPublicProfileCreateRequest** | **LinkPublicProfileCreateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **createLinkTarget**
> LinkTargetSchema createLinkTarget(linkTargetCreateRequest)

Add a page of the domain to its priority list.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkTargetCreateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkTargetCreateRequest: LinkTargetCreateRequest; //

const { status, data } = await apiInstance.createLinkTarget(
    domainId,
    workspaceId,
    linkTargetCreateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkTargetCreateRequest** | **LinkTargetCreateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkTargetSchema**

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

# **deleteLinkPartner**
> Completed deleteLinkPartner()

Delete a link partner; their backlinks stay monitored.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let partnerId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteLinkPartner(
    partnerId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **partnerId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **deleteLinkPartnerDomain**
> Completed deleteLinkPartnerDomain()


### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let partnerId: string; // (default to undefined)
let domain: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let isPublic: boolean; //Delete from your own public profile (optional) (default to false)

const { status, data } = await apiInstance.deleteLinkPartnerDomain(
    partnerId,
    domain,
    workspaceId,
    isPublic
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **partnerId** | [**string**] |  | defaults to undefined|
| **domain** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **isPublic** | [**boolean**] | Delete from your own public profile | (optional) defaults to false|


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

# **deleteLinkPublicProfile**
> Completed deleteLinkPublicProfile()

Delete your public profile.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteLinkPublicProfile(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **deleteLinkTarget**
> Completed deleteLinkTarget()

Remove a page from the priority list; its backlinks stay monitored.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let targetId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.deleteLinkTarget(
    domainId,
    targetId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **targetId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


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

# **evaluateLinkOffer**
> LinkOfferEvaluationResponse evaluateLinkOffer(linkOfferRequest)

Rank the domain\'s priority pages for a link from the offered page.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkOfferRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkOfferRequest: LinkOfferRequest; //

const { status, data } = await apiInstance.evaluateLinkOffer(
    domainId,
    workspaceId,
    linkOfferRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkOfferRequest** | **LinkOfferRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkOfferEvaluationResponse**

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

# **getLinkPartner**
> LinkPartnerSchema getLinkPartner()

Return one link partner with offered-domain metrics.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let partnerId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Owned domain used for incoming and outgoing link counts (optional) (default to undefined)

const { status, data } = await apiInstance.getLinkPartner(
    partnerId,
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **partnerId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Owned domain used for incoming and outgoing link counts | (optional) defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **getLinkPublicProfile**
> LinkPublicProfileResponse getLinkPublicProfile()

Return your public link exchange profile, or null before you create it.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getLinkPublicProfile(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPublicProfileResponse**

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

# **getLinkTargetAnchorMix**
> LinkTargetAnchorMixResponse getLinkTargetAnchorMix()

Return the anchor mix of a priority page and the next anchor to ask for.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let targetId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.getLinkTargetAnchorMix(
    domainId,
    targetId,
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **targetId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkTargetAnchorMixResponse**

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

# **getLinkTargetImpact**
> LinkTargetImpactResponse getLinkTargetImpact()

Return a priority page\'s traffic and position beside its live links.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let targetId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let days: number; //Days back from today (optional) (default to 180)

const { status, data } = await apiInstance.getLinkTargetImpact(
    domainId,
    targetId,
    workspaceId,
    days
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **domainId** | [**string**] |  | defaults to undefined|
| **targetId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **days** | [**number**] | Days back from today | (optional) defaults to 180|


### Return type

**LinkTargetImpactResponse**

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

# **listLinkPartnerPriceCurrencies**
> LinkPartnerCurrenciesResponse listLinkPartnerPriceCurrencies()

Return the currencies a domain price may be quoted in.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listLinkPartnerPriceCurrencies(
    workspaceId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerCurrenciesResponse**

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

# **listLinkPartners**
> LinkPartnerListResponse listLinkPartners()

Return every link partner with how many links they supplied.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let domainId: string; //Owned domain used for incoming and outgoing link counts (optional) (default to undefined)

const { status, data } = await apiInstance.listLinkPartners(
    workspaceId,
    domainId
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|
| **domainId** | [**string**] | Owned domain used for incoming and outgoing link counts | (optional) defaults to undefined|


### Return type

**LinkPartnerListResponse**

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

# **listLinkTargets**
> LinkTargetListResponse listLinkTargets()

Return the domain\'s priority pages with their link counts.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.listLinkTargets(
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

**LinkTargetListResponse**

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

# **suggestLinkTargets**
> LinkTargetCandidatesResponse suggestLinkTargets()

Propose pages close to page one that could become priority pages.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)

const { status, data } = await apiInstance.suggestLinkTargets(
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

**LinkTargetCandidatesResponse**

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

# **updateLinkPartner**
> LinkPartnerSchema updateLinkPartner(linkPartnerUpdateRequest)

Change a link partner\'s details.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPartnerUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let partnerId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkPartnerUpdateRequest: LinkPartnerUpdateRequest; //

const { status, data } = await apiInstance.updateLinkPartner(
    partnerId,
    workspaceId,
    linkPartnerUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPartnerUpdateRequest** | **LinkPartnerUpdateRequest**|  | |
| **partnerId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **updateLinkPublicProfile**
> LinkPartnerSchema updateLinkPublicProfile(linkPartnerUpdateRequest)

Change your public profile\'s details, domains, prices or visibility.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkPartnerUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let workspaceId: string; //Workspace scope (default to undefined)
let linkPartnerUpdateRequest: LinkPartnerUpdateRequest; //

const { status, data } = await apiInstance.updateLinkPublicProfile(
    workspaceId,
    linkPartnerUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkPartnerUpdateRequest** | **LinkPartnerUpdateRequest**|  | |
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkPartnerSchema**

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

# **updateLinkTarget**
> LinkTargetSchema updateLinkTarget(linkTargetUpdateRequest)

Change a priority page\'s priority, target, monthly limit or note.

### Example

```typescript
import {
    AmICitedLinkExchangeApi,
    Configuration,
    LinkTargetUpdateRequest
} from 'flowhunt';

const configuration = new Configuration();
const apiInstance = new AmICitedLinkExchangeApi(configuration);

let domainId: string; // (default to undefined)
let targetId: string; // (default to undefined)
let workspaceId: string; //Workspace scope (default to undefined)
let linkTargetUpdateRequest: LinkTargetUpdateRequest; //

const { status, data } = await apiInstance.updateLinkTarget(
    domainId,
    targetId,
    workspaceId,
    linkTargetUpdateRequest
);
```

### Parameters

|Name | Type | Description  | Notes|
|------------- | ------------- | ------------- | -------------|
| **linkTargetUpdateRequest** | **LinkTargetUpdateRequest**|  | |
| **domainId** | [**string**] |  | defaults to undefined|
| **targetId** | [**string**] |  | defaults to undefined|
| **workspaceId** | [**string**] | Workspace scope | defaults to undefined|


### Return type

**LinkTargetSchema**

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

