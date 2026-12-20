# SiteAuditLivePageSchema

Extraction facts durable before graph analysis and final report writes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**url_key** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**status_code** | **number** |  | [default to undefined]
**final_url** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [default to undefined]
**response_ms** | **number** |  | [default to undefined]
**word_count** | **number** |  | [default to undefined]
**internal_links** | **number** |  | [default to undefined]
**external_links** | **number** |  | [default to undefined]
**error** | **string** |  | [default to undefined]

## Example

```typescript
import { SiteAuditLivePageSchema } from 'flowhunt';

const instance: SiteAuditLivePageSchema = {
    url,
    url_key,
    title,
    status_code,
    final_url,
    fetched_at,
    response_ms,
    word_count,
    internal_links,
    external_links,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
