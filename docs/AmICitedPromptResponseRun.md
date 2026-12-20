# AmICitedPromptResponseRun

One scraped answer for a (prompt, provider) at a point in time, with the sources cited and brands mentioned in that specific run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**response_id** | **string** |  | [default to undefined]
**provider** | **string** |  | [default to undefined]
**run_at** | **string** |  | [optional] [default to undefined]
**answer** | **string** |  | [default to undefined]
**sources** | [**Array&lt;AmICitedPromptDetailSource&gt;**](AmICitedPromptDetailSource.md) |  | [optional] [default to undefined]
**brands** | [**Array&lt;AmICitedPromptDetailBrand&gt;**](AmICitedPromptDetailBrand.md) |  | [optional] [default to undefined]
**ads** | [**Array&lt;AmICitedResponseAd&gt;**](AmICitedResponseAd.md) |  | [optional] [default to undefined]
**products** | [**Array&lt;AmICitedResponseProduct&gt;**](AmICitedResponseProduct.md) |  | [optional] [default to undefined]
**serp_features** | [**AmICitedSerpFeatures**](AmICitedSerpFeatures.md) |  | [optional] [default to undefined]
**collector** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptResponseRun } from 'flowhunt';

const instance: AmICitedPromptResponseRun = {
    response_id,
    provider,
    run_at,
    answer,
    sources,
    brands,
    ads,
    products,
    serp_features,
    collector,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
