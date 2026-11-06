# CruxImportTriggerResponse

Response after manually triggering an import; echoes current status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started** | **boolean** |  | [optional] [default to false]
**last_imported_at** | **string** |  | [optional] [default to undefined]
**status** | **string** |  | [optional] [default to 'dispatched']

## Example

```typescript
import { CruxImportTriggerResponse } from 'flowhunt';

const instance: CruxImportTriggerResponse = {
    started,
    last_imported_at,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
