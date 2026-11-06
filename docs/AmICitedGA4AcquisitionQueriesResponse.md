# AmICitedGA4AcquisitionQueriesResponse

Allocated organic query value with the coverage it was divided by.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**reporting_currency_code** | **string** |  | [default to undefined]
**outcome_window_days** | **number** |  | [default to undefined]
**coverage** | **number** |  | [default to undefined]
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | [default to undefined]
**items** | [**Array&lt;AmICitedAcquisitionQueryRowResponse&gt;**](AmICitedAcquisitionQueryRowResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedGA4AcquisitionQueriesResponse } from 'flowhunt';

const instance: AmICitedGA4AcquisitionQueriesResponse = {
    connected,
    has_data,
    reporting_currency_code,
    outcome_window_days,
    coverage,
    health,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
