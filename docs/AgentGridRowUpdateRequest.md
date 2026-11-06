# AgentGridRowUpdateRequest

Schema for partially updating a row\'s cells.  Only the keys in ``data`` are touched; other fields on the row stay as-is. Unique-key fields are rejected upstream — the document _id is derived from them at insert time, so they can\'t be changed in place.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | **{ [key: string]: any; }** | Partial row data; only included fields are written. | [default to undefined]

## Example

```typescript
import { AgentGridRowUpdateRequest } from 'flowhunt';

const instance: AgentGridRowUpdateRequest = {
    data,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
