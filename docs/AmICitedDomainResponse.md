# AmICitedDomainResponse

Response schema for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_hash** | **string** |  | [default to undefined]
**domain_name** | **string** |  | [default to undefined]
**homepage_url** | **string** |  | [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**tags** | **Array&lt;string | null&gt;** |  | [optional] [default to undefined]
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] [default to undefined]
**cms_source** | **string** |  | [optional] [default to undefined]
**cms_mcp_connector_ids** | **Array&lt;string | null&gt;** |  | [optional] [default to undefined]
**is_active** | **boolean** |  | [default to undefined]
**sitemap_annotations_enabled** | **boolean** |  | [default to undefined]
**page_query_mode** | [**PageQueryMode**](PageQueryMode.md) |  | [default to undefined]
**page_query_parameters** | **Array&lt;string&gt;** |  | [default to undefined]
**trailing_slash_style** | [**TrailingSlashStyle**](TrailingSlashStyle.md) |  | [default to undefined]
**trailing_slash_resolved** | [**TrailingSlashStyle**](TrailingSlashStyle.md) |  | [optional] [default to undefined]
**credit_blocked_at** | **string** |  | [optional] [default to undefined]
**crawl_header_names** | **Array&lt;string | null&gt;** |  | [optional] [default to undefined]
**crawl_headers** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedDomainResponse } from 'flowhunt';

const instance: AmICitedDomainResponse = {
    domain_id,
    workspace_id,
    domain_hash,
    domain_name,
    homepage_url,
    brand_name,
    tags,
    alert_settings,
    cms_source,
    cms_mcp_connector_ids,
    is_active,
    sitemap_annotations_enabled,
    page_query_mode,
    page_query_parameters,
    trailing_slash_style,
    trailing_slash_resolved,
    credit_blocked_at,
    crawl_header_names,
    crawl_headers,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
