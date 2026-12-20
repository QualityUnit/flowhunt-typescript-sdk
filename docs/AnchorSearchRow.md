# AnchorSearchRow

One bounded query-grain or site-query-grain analysis row.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_key** | **string** |  | [default to undefined]
**query** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**landing_pages** | **number** |  | [default to undefined]
**graph_quality** | **string** |  | [default to undefined]
**exact_link_occurrences** | **number** |  | [default to undefined]
**wordform_link_occurrences** | **number** |  | [default to undefined]
**exact_referring_pages** | **number** |  | [default to undefined]
**wordform_referring_pages** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [default to undefined]
**anchor_examples** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AnchorSearchRow } from 'flowhunt';

const instance: AnchorSearchRow = {
    query_key,
    query,
    destination_url,
    landing_pages,
    graph_quality,
    exact_link_occurrences,
    wordform_link_occurrences,
    exact_referring_pages,
    wordform_referring_pages,
    clicks,
    impressions,
    ctr,
    avg_position,
    anchor_examples,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
