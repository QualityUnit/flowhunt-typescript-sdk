# LinkRuleImportStartResponse

Acknowledges an accepted import; the rows are inserted in the background.  Insertion runs in a Celery task, so no per-row created/failed list comes back here. The task logs a created/failed summary and skips bad rows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_rows** | **number** |  | [optional] [default to 0]
**message** | **string** |  | [optional] [default to '']

## Example

```typescript
import { LinkRuleImportStartResponse } from 'flowhunt';

const instance: LinkRuleImportStartResponse = {
    total_rows,
    message,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
