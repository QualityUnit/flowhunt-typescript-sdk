# BrandBookResponse

A domain\'s sections with how complete the book is.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** |  | [default to undefined]
**sections** | [**Array&lt;BrandBookSection&gt;**](BrandBookSection.md) |  | [default to undefined]
**missing_kinds** | [**Array&lt;BrandBookSectionKind&gt;**](BrandBookSectionKind.md) |  | [default to undefined]
**completeness** | [**BrandBookCompleteness**](BrandBookCompleteness.md) |  | [default to undefined]

## Example

```typescript
import { BrandBookResponse } from 'flowhunt';

const instance: BrandBookResponse = {
    domain_id,
    sections,
    missing_kinds,
    completeness,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
