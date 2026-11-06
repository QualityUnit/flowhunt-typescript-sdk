# AmICitedIndexBloatVerdictResponse

What Google\'s URL Inspection says about one page, when we have it.  Every field is null for a page nobody has inspected, and that is a different answer from \"not indexed\". The report renders the two differently and the response carries the counts that let it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | **string** |  | [optional] [default to undefined]
**coverage_state** | **string** |  | [optional] [default to undefined]
**indexing_state** | **string** |  | [optional] [default to undefined]
**robots_txt_state** | **string** |  | [optional] [default to undefined]
**page_fetch_state** | **string** |  | [optional] [default to undefined]
**google_canonical** | **string** |  | [optional] [default to undefined]
**last_crawl_time** | **string** |  | [optional] [default to undefined]
**inspected_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIndexBloatVerdictResponse } from 'flowhunt';

const instance: AmICitedIndexBloatVerdictResponse = {
    verdict,
    coverage_state,
    indexing_state,
    robots_txt_state,
    page_fetch_state,
    google_canonical,
    last_crawl_time,
    inspected_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
