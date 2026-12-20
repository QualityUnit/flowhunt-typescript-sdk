# LinkTargetUpdateRequest

Changes to a priority page; omitted fields stay as they are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | [optional] [default to undefined]
**target_links** | **number** |  | [optional] [default to undefined]
**max_new_links_per_month** | **number** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkTargetUpdateRequest } from 'flowhunt';

const instance: LinkTargetUpdateRequest = {
    priority,
    target_links,
    max_new_links_per_month,
    note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
