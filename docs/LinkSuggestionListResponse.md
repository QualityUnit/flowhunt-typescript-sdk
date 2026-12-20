# LinkSuggestionListResponse

One page of suggestions.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**suggestions** | [**Array&lt;AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema&gt;**](AppPresentationSchemasResponsesAmicitedLinkBuildingLinkSuggestionSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]
**page** | **number** |  | [optional] [default to 1]
**page_size** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { LinkSuggestionListResponse } from 'flowhunt';

const instance: LinkSuggestionListResponse = {
    suggestions,
    total,
    page,
    page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
