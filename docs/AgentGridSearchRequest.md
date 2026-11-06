# AgentGridSearchRequest

Schema for searching rows in an agent grid.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  | [optional] [default to undefined]
**filters** | [**{ [key: string]: AgentGridExportCsvRequestFiltersValue; }**](AgentGridExportCsvRequestFiltersValue.md) |  | [optional] [default to undefined]
**limit** | **number** | Maximum number of rows to return | [optional] [default to 50]
**pagination** | [**Pagination**](Pagination.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentGridSearchRequest } from 'flowhunt';

const instance: AgentGridSearchRequest = {
    query,
    filters,
    limit,
    pagination,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
