# KeywordIdeasPage

One page of keyword ideas and how it was produced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provenance** | [**PlannerProvenance**](PlannerProvenance.md) |  | [default to undefined]
**seed_keywords** | **Array&lt;string&gt;** |  | [default to undefined]
**seed_url** | **string** |  | [optional] [default to undefined]
**items** | [**Array&lt;KeywordIdeaRow&gt;**](KeywordIdeaRow.md) |  | [default to undefined]
**excluded_count** | **number** |  | [optional] [default to 0]
**next_page_token** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordIdeasPage } from 'flowhunt';

const instance: KeywordIdeasPage = {
    provenance,
    seed_keywords,
    seed_url,
    items,
    excluded_count,
    next_page_token,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
