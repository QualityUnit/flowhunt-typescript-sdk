# AmICitedPlatformPreviewHeadline

A headline value and the nullable daily series behind it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**value** | **number** |  | [default to undefined]
**label** | **string** |  | [default to undefined]
**series** | **Array&lt;number | null&gt;** | Requested days in order. Null means unavailable, not zero. | [default to undefined]
**unit** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPlatformPreviewHeadline } from 'flowhunt';

const instance: AmICitedPlatformPreviewHeadline = {
    value,
    label,
    series,
    unit,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
