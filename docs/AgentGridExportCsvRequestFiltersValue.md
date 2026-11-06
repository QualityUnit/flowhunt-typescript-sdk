# AgentGridExportCsvRequestFiltersValue


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**op** | **string** |  | [optional] [default to OpEnum_Range]
**value** | **string** |  | [default to undefined]
**values** | **Array&lt;any&gt;** | Set of allowed values (any-of) | [default to undefined]
**fuzzy** | **boolean** | When true, emits &#x60;&#x60;fuzziness: AUTO&#x60;&#x60; for typo-tolerant matching. | [optional] [default to true]
**gte** | [****](.md) |  | [optional] [default to undefined]
**lte** | [****](.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AgentGridExportCsvRequestFiltersValue } from 'flowhunt';

const instance: AgentGridExportCsvRequestFiltersValue = {
    op,
    value,
    values,
    fuzzy,
    gte,
    lte,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
