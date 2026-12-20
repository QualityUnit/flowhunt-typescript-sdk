# LinkSiteSummarySchema

DataForSEO\'s backlink summary and organic estimate of a page or a site.  ``found`` is false when the link index has never seen the target.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** |  | [default to undefined]
**found** | **boolean** |  | [optional] [default to false]
**rank** | **number** |  | [optional] [default to undefined]
**spam_score** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**referring_domains_nofollow** | **number** |  | [optional] [default to undefined]
**referring_main_domains** | **number** |  | [optional] [default to undefined]
**referring_ips** | **number** |  | [optional] [default to undefined]
**referring_subnets** | **number** |  | [optional] [default to undefined]
**referring_pages** | **number** |  | [optional] [default to undefined]
**referring_pages_nofollow** | **number** |  | [optional] [default to undefined]
**broken_backlinks** | **number** |  | [optional] [default to undefined]
**internal_links_count** | **number** |  | [optional] [default to undefined]
**external_links_count** | **number** |  | [optional] [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**platform_types** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**organic_keywords** | **number** |  | [optional] [default to undefined]
**organic_etv** | **number** |  | [optional] [default to undefined]
**link_attributes** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**link_types** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**link_locations** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**link_countries** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**link_tlds** | **{ [key: string]: number; }** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkSiteSummarySchema } from 'flowhunt';

const instance: LinkSiteSummarySchema = {
    target,
    found,
    rank,
    spam_score,
    backlinks,
    referring_domains,
    referring_domains_nofollow,
    referring_main_domains,
    referring_ips,
    referring_subnets,
    referring_pages,
    referring_pages_nofollow,
    broken_backlinks,
    internal_links_count,
    external_links_count,
    first_seen,
    country,
    platform_types,
    organic_keywords,
    organic_etv,
    link_attributes,
    link_types,
    link_locations,
    link_countries,
    link_tlds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
