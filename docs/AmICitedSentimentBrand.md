# AmICitedSentimentBrand

One brand\'s share of voice and how favourably the answers treat it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**normalized** | **string** |  | [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**is_competitor** | **boolean** |  | [optional] [default to false]
**mentions** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**scored** | **number** |  | [default to undefined]
**avg** | **number** |  | [optional] [default to undefined]
**prev_avg** | **number** |  | [optional] [default to undefined]
**positive** | **number** |  | [default to undefined]
**neutral** | **number** |  | [default to undefined]
**negative** | **number** |  | [default to undefined]
**entity_type** | **string** |  | [optional] [default to undefined]
**products** | [**Array&lt;AmICitedSentimentBrandProduct&gt;**](AmICitedSentimentBrandProduct.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSentimentBrand } from 'flowhunt';

const instance: AmICitedSentimentBrand = {
    name,
    normalized,
    domain,
    is_you,
    is_competitor,
    mentions,
    share,
    scored,
    avg,
    prev_avg,
    positive,
    neutral,
    negative,
    entity_type,
    products,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
