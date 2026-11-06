# AmICitedGA4ReportResponse

Common report state plus one report\'s typed row payload.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**connected** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**metadata** | [**AmICitedGA4ReportMetadataResponse**](AmICitedGA4ReportMetadataResponse.md) |  | [default to undefined]
**health** | [**AmICitedReportHealthResponse**](AmICitedReportHealthResponse.md) |  | [default to undefined]
**items** | [**Array&lt;AmICitedGA4ReportResponseItemsInner&gt;**](AmICitedGA4ReportResponseItemsInner.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedGA4ReportResponse } from 'flowhunt';

const instance: AmICitedGA4ReportResponse = {
    connected,
    has_data,
    metadata,
    health,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
