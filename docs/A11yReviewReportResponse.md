# A11yReviewReportResponse

Accessibility-tree review for one page (homepage or arbitrary URL).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**host** | **string** |  | [default to undefined]
**is_homepage** | **boolean** |  | [optional] [default to false]
**http_status** | **number** |  | [optional] [default to undefined]
**fetch_error** | **string** |  | [optional] [default to undefined]
**checks** | [**Array&lt;A11yCheckResultSchema&gt;**](A11yCheckResultSchema.md) |  | [optional] [default to undefined]
**score** | **number** |  | [default to undefined]
**generated_at** | **string** |  | [default to undefined]
**webmcp_detected** | **boolean** |  | [optional] [default to false]
**webmcp_kind** | **string** |  | [optional] [default to 'none']
**webmcp_message** | **string** |  | [optional] [default to '']
**webmcp_tools** | [**Array&lt;WebMcpToolSchema&gt;**](WebMcpToolSchema.md) |  | [optional] [default to undefined]
**commerce_acp_detected** | **boolean** |  | [optional] [default to false]
**commerce_ucp_detected** | **boolean** |  | [optional] [default to false]
**commerce_protocols** | [**Array&lt;CommerceProtocolSchema&gt;**](CommerceProtocolSchema.md) |  | [optional] [default to undefined]
**robots** | [**RobotsAnalysisSchema**](RobotsAnalysisSchema.md) |  | [optional] [default to undefined]
**domain_registration** | [**DomainRegistrationSchema**](DomainRegistrationSchema.md) |  | [optional] [default to undefined]
**tls** | [**TlsCertificateSchema**](TlsCertificateSchema.md) |  | [optional] [default to undefined]
**common_crawl** | [**CommonCrawlSchema**](CommonCrawlSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { A11yReviewReportResponse } from 'flowhunt';

const instance: A11yReviewReportResponse = {
    url,
    host,
    is_homepage,
    http_status,
    fetch_error,
    checks,
    score,
    generated_at,
    webmcp_detected,
    webmcp_kind,
    webmcp_message,
    webmcp_tools,
    commerce_acp_detected,
    commerce_ucp_detected,
    commerce_protocols,
    robots,
    domain_registration,
    tls,
    common_crawl,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
