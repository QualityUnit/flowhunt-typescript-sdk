# AmICitedPlatformPreviewCard

The aggregate belonging to one report card.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**report_key** | **string** |  | [default to undefined]
**headline** | [**AmICitedPlatformPreviewHeadline**](AmICitedPlatformPreviewHeadline.md) |  | [optional] [default to undefined]
**rows** | [**Array&lt;AmICitedPlatformPreviewRow&gt;**](AmICitedPlatformPreviewRow.md) |  | [optional] [default to undefined]
**hours** | [**Array&lt;AmICitedPlatformPreviewHour&gt;**](AmICitedPlatformPreviewHour.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPlatformPreviewCard } from 'flowhunt';

const instance: AmICitedPlatformPreviewCard = {
    platform,
    report_key,
    headline,
    rows,
    hours,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
