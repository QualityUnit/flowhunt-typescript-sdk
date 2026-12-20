# AmICitedLocalResultsSubmitRequest

One batch of AI answers checked in the user\'s own browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | The tracked domain every result in this batch belongs to. | [default to undefined]
**collector** | [**LocalResultCollector**](LocalResultCollector.md) | What collected the answers. Only &#x60;desktop&#x60; is accepted. | [optional] [default to undefined]
**results** | [**Array&lt;LocalResultItem&gt;**](LocalResultItem.md) | The checked answers, at most 100 per call. One result is kept per prompt, engine, country and UTC day; sending the same day again updates it. | [default to undefined]

## Example

```typescript
import { AmICitedLocalResultsSubmitRequest } from 'flowhunt';

const instance: AmICitedLocalResultsSubmitRequest = {
    domain_id,
    collector,
    results,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
