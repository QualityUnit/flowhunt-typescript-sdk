# AmICitedSerpFeatures

What the results page a run was read from showed besides organic links.  ``item_types`` is every element type the page had, organic included. Absent (``None``) on a run means the page was not captured, not that it was plain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**item_types** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**se_results_count** | **number** |  | [optional] [default to undefined]
**features** | [**Array&lt;AmICitedSerpFeature&gt;**](AmICitedSerpFeature.md) |  | [optional] [default to undefined]
**answer_features** | [**AmICitedAnswerFeatures**](AmICitedAnswerFeatures.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSerpFeatures } from 'flowhunt';

const instance: AmICitedSerpFeatures = {
    item_types,
    se_results_count,
    features,
    answer_features,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
