# SemanticPoint

One plotted point in the semantic map payload (2D, clustered).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**x** | **number** |  | [default to undefined]
**y** | **number** |  | [default to undefined]
**type** | [**SemanticPointType**](SemanticPointType.md) |  | [default to undefined]
**cluster** | **string** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**text** | **string** |  | [default to undefined]

## Example

```typescript
import { SemanticPoint } from 'flowhunt';

const instance: SemanticPoint = {
    id,
    x,
    y,
    type,
    cluster,
    url,
    text,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
