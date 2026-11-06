# AmICitedBrandOverrideCreateRequest

Merge a brand into another, or never suggest it as a competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**brand_name** | **string** | The brand as shown. | [default to undefined]
**action** | [**BrandOverrideAction**](BrandOverrideAction.md) | merge: count this brand under target_name. hide: never suggest it as a detected competitor. | [default to undefined]
**target_name** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedBrandOverrideCreateRequest } from 'flowhunt';

const instance: AmICitedBrandOverrideCreateRequest = {
    brand_name,
    action,
    target_name,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
