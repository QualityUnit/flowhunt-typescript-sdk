# FlowBatchCsvExportRequest

Body for the CSV export endpoint.  ``exclude_columns`` behaves exactly as in :class:`FlowBatchExportRequest`; there is no ``format`` here because the file format is the endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exclude_columns** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { FlowBatchCsvExportRequest } from 'flowhunt';

const instance: FlowBatchCsvExportRequest = {
    exclude_columns,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
