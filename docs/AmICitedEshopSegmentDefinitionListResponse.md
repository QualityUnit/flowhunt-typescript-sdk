# AmICitedEshopSegmentDefinitionListResponse

Every definition a domain has saved, and what a new one may say.  The vocabulary rides along with the list rather than sitting on an endpoint of its own, because the builder screen needs both to render at all and a second round trip to draw a dropdown is a second way for the two to disagree about which fields exist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**definitions** | [**Array&lt;AmICitedEshopSegmentDefinitionResponse&gt;**](AmICitedEshopSegmentDefinitionResponse.md) |  | [default to undefined]
**available_fields** | **Array&lt;string&gt;** | Every customer field a condition may name, derived from the segment mart\&#39;s own columns rather than listed by hand. | [default to undefined]
**available_operators** | **Array&lt;string&gt;** |  | [default to undefined]
**max_depth** | **number** |  | [optional] [default to 3]
**max_predicates** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { AmICitedEshopSegmentDefinitionListResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentDefinitionListResponse = {
    definitions,
    available_fields,
    available_operators,
    max_depth,
    max_predicates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
