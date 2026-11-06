# CompareCoverageRowSchema

Per-query coverage of the target vs the cited pages.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **string** |  | [default to undefined]
**target_similarity** | **number** |  | [default to undefined]
**best_cited_similarity** | **number** |  | [default to undefined]
**status** | **string** |  | [default to undefined]

## Example

```typescript
import { CompareCoverageRowSchema } from 'flowhunt';

const instance: CompareCoverageRowSchema = {
    query_text,
    target_similarity,
    best_cited_similarity,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
