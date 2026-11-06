# ContentScoreSignalRowSchema

One model input and its value for every comparison source.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** |  | [default to undefined]
**values** | **Array&lt;number | null&gt;** |  | [default to undefined]
**expected_rank_delta** | **number** |  | [optional] [default to undefined]
**modeled** | **boolean** |  | [optional] [default to true]
**title** | **string** | Readable title; full meaning is available through the catalogue tool. | [readonly] [default to undefined]

## Example

```typescript
import { ContentScoreSignalRowSchema } from 'flowhunt';

const instance: ContentScoreSignalRowSchema = {
    key,
    values,
    expected_rank_delta,
    modeled,
    title,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
