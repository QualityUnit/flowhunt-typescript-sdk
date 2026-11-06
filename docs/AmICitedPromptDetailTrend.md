# AmICitedPromptDetailTrend

Date axis, providers, and per-scope series for the prompt trend chart.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**dates** | **Array&lt;string&gt;** |  | [default to undefined]
**providers** | [**Array&lt;AmICitedPromptTrendProvider&gt;**](AmICitedPromptTrendProvider.md) |  | [default to undefined]
**series_by_scope** | **{ [key: string]: Array&lt;AmICitedPromptTrendSeries&gt;; }** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptDetailTrend } from 'flowhunt';

const instance: AmICitedPromptDetailTrend = {
    dates,
    providers,
    series_by_scope,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
