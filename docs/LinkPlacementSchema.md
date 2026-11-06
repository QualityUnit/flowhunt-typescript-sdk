# LinkPlacementSchema

One shop resource carrying links written by a rule.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**resource_type** | **string** |  | [default to undefined]
**external_resource_id** | **string** |  | [default to undefined]
**resource_url** | **string** |  | [optional] [default to undefined]
**resource_title** | **string** |  | [optional] [default to undefined]
**links_written** | **number** |  | [optional] [default to 0]
**rule_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**last_applied_at** | **string** |  | [optional] [default to undefined]
**last_removed_at** | **string** |  | [optional] [default to undefined]
**last_error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPlacementSchema } from 'flowhunt';

const instance: LinkPlacementSchema = {
    platform,
    resource_type,
    external_resource_id,
    resource_url,
    resource_title,
    links_written,
    rule_ids,
    last_applied_at,
    last_removed_at,
    last_error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
