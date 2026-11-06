# SiteAuditPlacementCountSchema

How many internal links sit in one place on the page.  ``target_pages`` and ``source_pages`` are what tell a navigation block from an editorial one: a nav links from every page to a handful, and body links are the other way round.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**placement** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**target_pages** | **number** |  | [default to undefined]
**source_pages** | **number** |  | [default to undefined]
**nofollow_links** | **number** |  | [default to undefined]

## Example

```typescript
import { SiteAuditPlacementCountSchema } from 'flowhunt';

const instance: SiteAuditPlacementCountSchema = {
    placement,
    links,
    target_pages,
    source_pages,
    nofollow_links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
