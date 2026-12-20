# KeywordIdeaRow

One keyword idea, ranked by relevance to the seeds before volume.  ``variant_group`` is the idea\'s words in sorted order: ideas that differ only in word order share it, and only the ``is_primary_variant`` one should be counted, because Google may report the same demand under each.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword** | **string** |  | [default to undefined]
**close_variants** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**demand_status** | [**DemandStatus**](DemandStatus.md) |  | [default to undefined]
**avg_monthly_searches** | **number** |  | [optional] [default to undefined]
**monthly_searches** | [**Array&lt;PlannerMonth&gt;**](PlannerMonth.md) |  | [optional] [default to undefined]
**competition** | **string** |  | [optional] [default to undefined]
**competition_index** | **number** |  | [optional] [default to undefined]
**low_top_of_page_bid_micros** | **number** |  | [optional] [default to undefined]
**high_top_of_page_bid_micros** | **number** |  | [optional] [default to undefined]
**average_cpc_micros** | **number** |  | [optional] [default to undefined]
**relevance** | **number** |  | [default to undefined]
**variant_group** | **string** |  | [default to undefined]
**is_primary_variant** | **boolean** |  | [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordIdeaRow } from 'flowhunt';

const instance: KeywordIdeaRow = {
    keyword,
    close_variants,
    demand_status,
    avg_monthly_searches,
    monthly_searches,
    competition,
    competition_index,
    low_top_of_page_bid_micros,
    high_top_of_page_bid_micros,
    average_cpc_micros,
    relevance,
    variant_group,
    is_primary_variant,
    intent,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
