# FlowBatchExportRequest

Body for the ZIP export endpoint.  ``exclude_columns`` optionally drops a caller-chosen subset of column keys/headers (input column keys, ``status``, structured-output field headers, ``output_artefacts``, ``error``) from the export. It is a deny list rather than an allow list because the column picker derives its choices from only the rows loaded in the UI (a possible subset of the batch); excluding the columns the user unticked keeps any column the picker never showed in the delivered file. Omitting it exports every column. ``format`` selects the tabular file inside the bundle (CSV or XLSX).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**exclude_columns** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**format** | **string** | Tabular file format inside the ZIP bundle | [optional] [default to FormatEnum_Csv]

## Example

```typescript
import { FlowBatchExportRequest } from 'flowhunt';

const instance: FlowBatchExportRequest = {
    exclude_columns,
    format,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
