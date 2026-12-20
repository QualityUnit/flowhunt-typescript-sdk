# CompetitorGapPagesResponse

The stored pages of one competitor gap site (#11366).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  | [default to undefined]
**site** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**competitors** | **Array&lt;string&gt;** | The competitors the site links to | [optional] [default to undefined]
**totals** | [**Array&lt;GapCompetitorSchema&gt;**](GapCompetitorSchema.md) | Links per competitor in the index; pages hold the top 100 each | [optional] [default to undefined]
**pages** | [**Array&lt;GapPageSchema&gt;**](GapPageSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorGapPagesResponse } from 'flowhunt';

const instance: CompetitorGapPagesResponse = {
    state,
    site,
    fetched_at,
    competitors,
    totals,
    pages,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
