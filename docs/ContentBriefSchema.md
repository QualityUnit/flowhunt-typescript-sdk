# ContentBriefSchema

What the ranking pages write that the page does not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**terms** | [**Array&lt;ContentBriefTermSchema&gt;**](ContentBriefTermSchema.md) |  | [optional] [default to undefined]
**missing_sections** | [**Array&lt;ContentBriefSectionSchema&gt;**](ContentBriefSectionSchema.md) |  | [optional] [default to undefined]
**outlines** | [**Array&lt;ContentBriefOutlineSchema&gt;**](ContentBriefOutlineSchema.md) |  | [optional] [default to undefined]
**questions** | [**Array&lt;ContentBriefQuestionSchema&gt;**](ContentBriefQuestionSchema.md) |  | [optional] [default to undefined]
**snippets** | [**ContentBriefSnippetsSchema**](ContentBriefSnippetsSchema.md) |  | [optional] [default to undefined]
**spec** | [**Array&lt;ContentBriefSpecRowSchema&gt;**](ContentBriefSpecRowSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { ContentBriefSchema } from 'flowhunt';

const instance: ContentBriefSchema = {
    terms,
    missing_sections,
    outlines,
    questions,
    snippets,
    spec,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
