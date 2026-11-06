# AmICitedShoppingProduct

One of the most shown products, described by its newest card.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [default to undefined]
**seller** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**image_url** | **string** |  | [optional] [default to undefined]
**price** | **number** |  | [optional] [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**rating_value** | **number** |  | [optional] [default to undefined]
**rating_votes** | **number** |  | [optional] [default to undefined]
**appearances** | **number** |  | [default to undefined]
**avg_position** | **number** |  | [optional] [default to undefined]
**channels** | **{ [key: string]: number; }** |  | [default to undefined]
**prompts** | [**Array&lt;AmICitedShoppingProductPrompt&gt;**](AmICitedShoppingProductPrompt.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedShoppingProduct } from 'flowhunt';

const instance: AmICitedShoppingProduct = {
    title,
    seller,
    url,
    image_url,
    price,
    currency,
    rating_value,
    rating_votes,
    appearances,
    avg_position,
    channels,
    prompts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
