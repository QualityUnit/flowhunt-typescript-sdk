# ContentScoreSignalsResponse

One page of explained signals; source ordering matches every value array.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**score_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**model_version** | **number** |  | [optional] [default to undefined]
**sources** | [**Array&lt;ContentScoreSignalSourceSchema&gt;**](ContentScoreSignalSourceSchema.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;ContentScoreSignalRowSchema&gt;**](ContentScoreSignalRowSchema.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**offset** | **number** |  | [default to undefined]

## Example

```typescript
import { ContentScoreSignalsResponse } from 'flowhunt';

const instance: ContentScoreSignalsResponse = {
    score_id,
    domain_id,
    status,
    model_version,
    sources,
    items,
    total,
    limit,
    offset,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
