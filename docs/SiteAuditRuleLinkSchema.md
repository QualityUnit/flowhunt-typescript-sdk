# SiteAuditRuleLinkSchema

One anchor and the page it points at, with how often the site links it.  Rolled up from the edges: `links` folds in every anchor with this wording, placement and destination, and `source_pages` is how many pages carry one. The source page is deliberately not here, because the question this row answers is which wording points where, not where each instance sits.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_url** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**source_pages** | **number** |  | [default to undefined]
**link_rule_id** | **string** |  | [optional] [default to undefined]
**matched_rule_id** | **string** |  | [optional] [default to undefined]
**rule_match** | **boolean** |  | [optional] [default to false]
**anchor_variants_complete** | **boolean** |  | [optional] [default to undefined]
**keyword** | **string** |  | [optional] [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**link_title** | **string** |  | [optional] [default to undefined]
**placement** | **string** |  | [default to undefined]
**drift_from_keyword** | **number** |  | [optional] [default to undefined]
**drift_from_destination** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditRuleLinkSchema } from 'flowhunt';

const instance: SiteAuditRuleLinkSchema = {
    target_url,
    links,
    source_pages,
    link_rule_id,
    matched_rule_id,
    rule_match,
    anchor_variants_complete,
    keyword,
    anchor_text,
    link_title,
    placement,
    drift_from_keyword,
    drift_from_destination,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
