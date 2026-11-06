# ContentBriefQuestionSchema

A question searchers or ranking pages ask, and whether the page answers it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**question** | **string** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**pages** | **number** |  | [optional] [default to 0]
**status** | **string** |  | [default to undefined]

## Example

```typescript
import { ContentBriefQuestionSchema } from 'flowhunt';

const instance: ContentBriefQuestionSchema = {
    question,
    source,
    pages,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
