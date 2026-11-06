# SiteAuditVocabularyTermSchema

One word, as the internal links use it and as searchers type it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**term** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**link_targets** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**queries** | **number** |  | [default to undefined]
**conversions** | **number** |  | [optional] [default to 0.0]
**paid_clicks** | **number** |  | [optional] [default to 0]
**paid_impressions** | **number** |  | [optional] [default to 0]
**paid_conversions** | **number** |  | [optional] [default to 0.0]
**x** | **number** |  | [optional] [default to undefined]
**y** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditVocabularyTermSchema } from 'flowhunt';

const instance: SiteAuditVocabularyTermSchema = {
    term,
    links,
    link_targets,
    clicks,
    impressions,
    queries,
    conversions,
    paid_clicks,
    paid_impressions,
    paid_conversions,
    x,
    y,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
