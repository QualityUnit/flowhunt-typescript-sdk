# LinkTargetCreateRequest

A page of the domain to add to its priority list.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | [optional] [default to undefined]
**target_links** | **number** |  | [optional] [default to undefined]
**max_new_links_per_month** | **number** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**only_if_empty** | **boolean** | Reject if the domain already has a priority page | [optional] [default to false]

## Example

```typescript
import { LinkTargetCreateRequest } from 'flowhunt';

const instance: LinkTargetCreateRequest = {
    url,
    priority,
    target_links,
    max_new_links_per_month,
    note,
    only_if_empty,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
