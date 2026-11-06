# CreditDailyFlowChartResponse

Per-flow stacked chart data for ChatBot Message cost over time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**per_day** | [**Array&lt;CreditDailyFlowChartDataRow&gt;**](CreditDailyFlowChartDataRow.md) | List of per-day per-flow cost rows | [default to undefined]
**flows** | **Array&lt;string&gt;** | Flow IDs present in the data, ordered by total cost descending | [default to undefined]

## Example

```typescript
import { CreditDailyFlowChartResponse } from 'flowhunt';

const instance: CreditDailyFlowChartResponse = {
    per_day,
    flows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
