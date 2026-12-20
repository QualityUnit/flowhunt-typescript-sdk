# AmICitedPromptDetailResponseEntry

One engine\'s full answer and extracted mentions for a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **string** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**ran** | **boolean** |  | [default to undefined]
**cited** | **boolean** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**run_at** | **string** |  | [optional] [default to undefined]
**answer** | **string** |  | [default to undefined]
**brands** | [**Array&lt;AmICitedPromptDetailBrand&gt;**](AmICitedPromptDetailBrand.md) |  | [default to undefined]
**sources** | [**Array&lt;AmICitedPromptDetailSource&gt;**](AmICitedPromptDetailSource.md) |  | [default to undefined]
**ads** | [**Array&lt;AmICitedResponseAd&gt;**](AmICitedResponseAd.md) |  | [optional] [default to undefined]
**products** | [**Array&lt;AmICitedResponseProduct&gt;**](AmICitedResponseProduct.md) |  | [optional] [default to undefined]
**serp_features** | [**AmICitedSerpFeatures**](AmICitedSerpFeatures.md) |  | [optional] [default to undefined]
**collector** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptDetailResponseEntry } from 'flowhunt';

const instance: AmICitedPromptDetailResponseEntry = {
    provider,
    label,
    ran,
    cited,
    position,
    run_at,
    answer,
    brands,
    sources,
    ads,
    products,
    serp_features,
    collector,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
