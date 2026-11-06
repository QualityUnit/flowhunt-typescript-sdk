# AmICitedContentChangeCohortResponse

One month of content work, and what it has earned since.  ``clicks_by_month`` and ``position_by_month`` are the cohort\'s rows of the matrix: index 0 is the month of the change itself, index 1 the month after. Short rows are correct rather than padded, because a March cohort has fewer months behind it than a January one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**cohort_month** | **string** |  | [default to undefined]
**change_type** | **string** |  | [default to undefined]
**changes** | **number** |  | [default to undefined]
**settled_changes** | **number** |  | [default to undefined]
**hits** | **number** |  | [default to undefined]
**hit_rate** | **number** |  | [optional] [default to undefined]
**clicks** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**clicks_by_month** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**position_by_month** | **Array&lt;number | null&gt;** |  | [optional] [default to undefined]
**pages_with_clicks_by_month** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**pages_with_impressions_by_month** | **Array&lt;number&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedContentChangeCohortResponse } from 'flowhunt';

const instance: AmICitedContentChangeCohortResponse = {
    cohort_month,
    change_type,
    changes,
    settled_changes,
    hits,
    hit_rate,
    clicks,
    impressions,
    position,
    clicks_by_month,
    position_by_month,
    pages_with_clicks_by_month,
    pages_with_impressions_by_month,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
