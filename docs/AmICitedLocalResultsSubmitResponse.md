# AmICitedLocalResultsSubmitResponse

Per-result outcomes of one upload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accepted** | **number** | Results stored or already stored. | [default to undefined]
**rejected** | **number** | Results that were not stored. | [default to undefined]
**results** | [**Array&lt;AmICitedLocalResultOutcomeItem&gt;**](AmICitedLocalResultOutcomeItem.md) | One outcome per submitted result, in request order. | [default to undefined]

## Example

```typescript
import { AmICitedLocalResultsSubmitResponse } from 'flowhunt';

const instance: AmICitedLocalResultsSubmitResponse = {
    accepted,
    rejected,
    results,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
