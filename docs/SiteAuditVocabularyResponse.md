# SiteAuditVocabularyResponse

How the words a site links with compare with the words it is found by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**scan_date** | **string** |  | [default to undefined]
**traffic_since** | **string** |  | [default to undefined]
**traffic_until** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**covered_clicks** | **number** |  | [default to undefined]
**total_clicks** | **number** |  | [default to undefined]
**coverage** | **number** |  | [optional] [default to undefined]
**covered_conversions** | **number** |  | [optional] [default to 0.0]
**total_conversions** | **number** |  | [optional] [default to 0.0]
**conversion_coverage** | **number** |  | [optional] [default to undefined]
**covered_paid_clicks** | **number** |  | [optional] [default to 0]
**total_paid_clicks** | **number** |  | [optional] [default to 0]
**paid_coverage** | **number** |  | [optional] [default to undefined]
**covered_keyword_clicks** | **number** |  | [optional] [default to 0]
**total_keyword_clicks** | **number** |  | [optional] [default to 0]
**keyword_coverage** | **number** |  | [optional] [default to undefined]
**terms** | [**Array&lt;SiteAuditVocabularyTermSchema&gt;**](SiteAuditVocabularyTermSchema.md) |  | [default to undefined]

## Example

```typescript
import { SiteAuditVocabularyResponse } from 'flowhunt';

const instance: SiteAuditVocabularyResponse = {
    run_id,
    scan_date,
    traffic_since,
    traffic_until,
    source,
    covered_clicks,
    total_clicks,
    coverage,
    covered_conversions,
    total_conversions,
    conversion_coverage,
    covered_paid_clicks,
    total_paid_clicks,
    paid_coverage,
    covered_keyword_clicks,
    total_keyword_clicks,
    keyword_coverage,
    terms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
