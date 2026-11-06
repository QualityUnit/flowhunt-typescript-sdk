# CreditDailyFlowChartDataRow

One day\'s ChatBot-Message cost split per flow.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** | Date in YYYY-MM-DD format | [default to undefined]
**flows** | **{ [key: string]: number; }** | Dictionary of flow_id to total ChatBot Message amount that day | [default to undefined]

## Example

```typescript
import { CreditDailyFlowChartDataRow } from 'flowhunt';

const instance: CreditDailyFlowChartDataRow = {
    date,
    flows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
