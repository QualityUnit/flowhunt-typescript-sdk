# BrandBookSectionUpdateRequest

Apply explicitly supplied mutable fields to a Brand Book section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**title** | **string** |  | [optional] [default to undefined]
**kind** | [**BrandBookSectionKind**](BrandBookSectionKind.md) |  | [optional] [default to undefined]
**description** | **string** |  | [optional] [default to undefined]
**body** | **string** |  | [optional] [default to undefined]
**load_mode** | [**BrandBookLoadMode**](BrandBookLoadMode.md) |  | [optional] [default to undefined]
**position** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { BrandBookSectionUpdateRequest } from 'flowhunt';

const instance: BrandBookSectionUpdateRequest = {
    title,
    kind,
    description,
    body,
    load_mode,
    position,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
