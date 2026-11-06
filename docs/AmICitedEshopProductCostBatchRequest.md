# AmICitedEshopProductCostBatchRequest

What several products cost from today onward.  Bounded because it is applied one product at a time against the same period rules as a single edit; a table\'s worth of products is hundreds, not hundreds of thousands, and the CSV import exists for the latter.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**costs** | [**Array&lt;AmICitedEshopProductCostSetRequest&gt;**](AmICitedEshopProductCostSetRequest.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopProductCostBatchRequest } from 'flowhunt';

const instance: AmICitedEshopProductCostBatchRequest = {
    costs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
