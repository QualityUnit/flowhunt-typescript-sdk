# AmICitedDomainUpdateRequest

Schema for updating an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**homepage_url** | **string** |  | [optional] [default to undefined]
**brand_name** | **string** |  | [optional] [default to undefined]
**is_active** | **boolean** |  | [optional] [default to undefined]
**sitemap_annotations_enabled** | **boolean** |  | [optional] [default to undefined]
**tags** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**alert_settings** | [**AmICitedAlertSettings**](AmICitedAlertSettings.md) |  | [optional] [default to undefined]
**page_query_mode** | [**PageQueryMode**](PageQueryMode.md) |  | [optional] [default to undefined]
**page_query_parameters** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**trailing_slash_style** | [**TrailingSlashStyle**](TrailingSlashStyle.md) |  | [optional] [default to undefined]
**crawl_headers** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDomainUpdateRequest } from 'flowhunt';

const instance: AmICitedDomainUpdateRequest = {
    homepage_url,
    brand_name,
    is_active,
    sitemap_annotations_enabled,
    tags,
    alert_settings,
    page_query_mode,
    page_query_parameters,
    trailing_slash_style,
    crawl_headers,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
