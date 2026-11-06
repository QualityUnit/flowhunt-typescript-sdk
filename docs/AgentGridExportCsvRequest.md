# AgentGridExportCsvRequest

Schema for exporting rows of an agent grid as CSV.  Body-only counterpart to ``AgentGridSearchRequest`` — same ``filters`` discriminated-union shape so the UI can hand the same object to both search and export. ``query`` is intentionally absent: the grid preview UI exposes column filters only, and embedding a free-text search in a download URL invites encoding edge cases that a JSON body sidesteps.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filters** | [**{ [key: string]: AgentGridExportCsvRequestFiltersValue; }**](AgentGridExportCsvRequestFiltersValue.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentGridExportCsvRequest } from 'flowhunt';

const instance: AgentGridExportCsvRequest = {
    filters,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
