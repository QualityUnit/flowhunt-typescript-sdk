# CoverageRowSchema

How well the cited sources answer one fan-out sub-query (panel A3).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**best_similarity** | **number** |  | [default to undefined]
**best_source_url** | **string** |  | [optional] [default to undefined]
**per_source_similarity** | **Array&lt;number&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CoverageRowSchema } from 'flowhunt';

const instance: CoverageRowSchema = {
    query_text,
    status,
    best_similarity,
    best_source_url,
    per_source_similarity,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
