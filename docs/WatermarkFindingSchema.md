# WatermarkFindingSchema

A deterministic text finding without source-context disclosure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**layer_id** | **string** |  | [default to undefined]
**type** | **string** |  | [default to undefined]
**code_point** | **string** |  | [default to undefined]
**unicode_name** | **string** |  | [default to undefined]
**category** | **string** |  | [default to undefined]
**code_point_index** | **number** |  | [default to undefined]
**byte_offset** | **number** |  | [default to undefined]
**risk** | **string** |  | [default to undefined]
**recommended_action** | **string** |  | [default to undefined]

## Example

```typescript
import { WatermarkFindingSchema } from 'flowhunt';

const instance: WatermarkFindingSchema = {
    layer_id,
    type,
    code_point,
    unicode_name,
    category,
    code_point_index,
    byte_offset,
    risk,
    recommended_action,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
