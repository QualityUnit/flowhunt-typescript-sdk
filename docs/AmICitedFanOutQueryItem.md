# AmICitedFanOutQueryItem

One categorized fan-out sub-query derived from a prompt.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**category_confidence** | **number** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**query_relevancy** | **number** |  | [optional] [default to undefined]
**search_volume** | **number** |  | [optional] [default to undefined]
**cpc** | **number** |  | [optional] [default to undefined]
**competition** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedFanOutQueryItem } from 'flowhunt';

const instance: AmICitedFanOutQueryItem = {
    query_text,
    category,
    category_confidence,
    intent,
    query_relevancy,
    search_volume,
    cpc,
    competition,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
