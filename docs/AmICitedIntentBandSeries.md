# AmICitedIntentBandSeries

One search intent\'s ranked-keyword count, day by day.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**intent** | **string** | One of the closed intent set, or &#x60;unlabelled&#x60; for a keyword the classification pass has not reached yet. | [default to undefined]
**points** | [**Array&lt;AmICitedIntentSeriesPoint&gt;**](AmICitedIntentSeriesPoint.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedIntentBandSeries } from 'flowhunt';

const instance: AmICitedIntentBandSeries = {
    intent,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
