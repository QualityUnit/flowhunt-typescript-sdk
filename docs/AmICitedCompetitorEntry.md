# AmICitedCompetitorEntry

A competitor domain\'s share-of-voice with its prior-period value.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_name** | **string** |  | [default to undefined]
**domain** | **string** |  | [optional] [default to undefined]
**mentions** | **number** |  | [default to undefined]
**share** | **number** |  | [default to undefined]
**prev_share** | **number** |  | [optional] [default to undefined]
**is_you** | **boolean** |  | [default to undefined]
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] [default to undefined]
**products** | [**Array&lt;AmICitedCompetitorProduct&gt;**](AmICitedCompetitorProduct.md) |  | [optional] [default to undefined]
**entity_type** | **string** |  | [optional] [default to undefined]
**suggestable** | **boolean** |  | [optional] [default to true]

## Example

```typescript
import { AmICitedCompetitorEntry } from 'flowhunt';

const instance: AmICitedCompetitorEntry = {
    domain_name,
    domain,
    mentions,
    share,
    prev_share,
    is_you,
    web_vitals,
    products,
    entity_type,
    suggestable,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
