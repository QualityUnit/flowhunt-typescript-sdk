# BrandBookSectionCreateRequest

Create one Brand Book section for an AmICited domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**kind** | [**BrandBookSectionKind**](BrandBookSectionKind.md) |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**description** | **string** |  | [optional] [default to '']
**body** | **string** |  | [optional] [default to '']
**load_mode** | [**BrandBookLoadMode**](BrandBookLoadMode.md) |  | [optional] [default to undefined]
**domain_id** | **string** |  | [default to undefined]

## Example

```typescript
import { BrandBookSectionCreateRequest } from 'flowhunt';

const instance: BrandBookSectionCreateRequest = {
    kind,
    title,
    description,
    body,
    load_mode,
    domain_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
