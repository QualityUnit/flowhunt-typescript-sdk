# AgentGridRowsBulkDeleteRequest

Schema for deleting rows in bulk from an agent grid.  Accepts either an explicit ``row_ids`` list (for checkbox-style selection) or the same per-column filter contract used for searching rows. Exactly one of the two must be provided.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**row_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**filters** | [**{ [key: string]: AgentGridExportCsvRequestFiltersValue; }**](AgentGridExportCsvRequestFiltersValue.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentGridRowsBulkDeleteRequest } from 'flowhunt';

const instance: AgentGridRowsBulkDeleteRequest = {
    row_ids,
    filters,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
