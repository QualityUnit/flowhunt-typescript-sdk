# ContentBriefSnippetSchema

Title, h1 and meta description with their lengths.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**rank** | **number** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to '']
**title_length** | **number** |  | [optional] [default to 0]
**h1** | **string** |  | [optional] [default to '']
**description** | **string** |  | [optional] [default to '']
**description_length** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { ContentBriefSnippetSchema } from 'flowhunt';

const instance: ContentBriefSnippetSchema = {
    rank,
    url,
    title,
    title_length,
    h1,
    description,
    description_length,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
