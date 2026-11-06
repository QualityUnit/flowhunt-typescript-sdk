# SiteAuditLinkSchema

One edge of a page as the graph holds it now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**target_url** | **string** |  | [default to undefined]
**target_host** | **string** |  | [default to undefined]
**relation** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**is_internal** | **boolean** |  | [default to undefined]
**placement** | **string** |  | [default to undefined]
**link_index** | **number** |  | [optional] [default to undefined]
**links_on_page** | **number** |  | [optional] [default to undefined]
**text_offset** | **number** |  | [optional] [default to undefined]
**text_length** | **number** |  | [optional] [default to undefined]
**in_paragraph** | **boolean** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**rel** | **string** |  | [optional] [default to undefined]
**nofollow** | **boolean** |  | [default to undefined]
**link_count** | **number** |  | [default to undefined]
**hreflang** | **string** |  | [optional] [default to undefined]
**first_seen** | **string** |  | [default to undefined]
**last_seen** | **string** |  | [default to undefined]
**removed_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditLinkSchema } from 'flowhunt';

const instance: SiteAuditLinkSchema = {
    source_url,
    target_url,
    target_host,
    relation,
    source,
    is_internal,
    placement,
    link_index,
    links_on_page,
    text_offset,
    text_length,
    in_paragraph,
    anchor_text,
    rel,
    nofollow,
    link_count,
    hreflang,
    first_seen,
    last_seen,
    removed_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
