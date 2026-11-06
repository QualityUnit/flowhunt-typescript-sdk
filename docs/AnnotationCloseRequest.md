# AnnotationCloseRequest

Human judgement used to close a whole annotation.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**verdict** | [**AnnotationClosureVerdict**](AnnotationClosureVerdict.md) |  | [default to undefined]
**reason** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AnnotationCloseRequest } from 'flowhunt';

const instance: AnnotationCloseRequest = {
    verdict,
    reason,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
