# AmICitedEshopSegmentDefinitionCustomersResponse

One page of a definition\'s matches, and how many it matched overall.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**customers** | [**Array&lt;AmICitedEshopSegmentDefinitionMatch&gt;**](AmICitedEshopSegmentDefinitionMatch.md) |  | [default to undefined]
**total** | **number** | Customers the predicate matches, not the page -- so the caller can say \&#39;412 customers match\&#39; without paging through all of them. | [default to undefined]
**offset** | **number** |  | [default to undefined]
**limit** | **number** |  | [default to undefined]
**max_page_size** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopSegmentDefinitionCustomersResponse } from 'flowhunt';

const instance: AmICitedEshopSegmentDefinitionCustomersResponse = {
    customers,
    total,
    offset,
    limit,
    max_page_size,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
