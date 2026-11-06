# GSCIndexCoverageItemResponse

One page\'s traffic beside Google\'s index verdict for it.  Every verdict field is optional because a page may not have been inspected yet — the report says \"not checked\", which is not the same as \"not indexed\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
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
import { GSCIndexCoverageItemResponse } from 'flowhunt';

const instance: GSCIndexCoverageItemResponse = {
    url,
    clicks,
    impressions,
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
