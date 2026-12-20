# LinkContentMatchSchema

How close the offered page\'s text is to one of our priority pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  | [default to undefined]
**similarity** | **number** | Whole-page text similarity, 0 to 1 | [default to undefined]
**passage_similarity** | **number** |  | [optional] [default to undefined]
**source_passage** | **string** |  | [optional] [default to undefined]
**target_passage** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkContentMatchSchema } from 'flowhunt';

const instance: LinkContentMatchSchema = {
    target_id,
    similarity,
    passage_similarity,
    source_passage,
    target_passage,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
