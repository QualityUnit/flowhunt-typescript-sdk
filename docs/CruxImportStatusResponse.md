# CruxImportStatusResponse

Import state for a domain\'s CrUX web-vitals data.  ``started`` is true once an import has run at all (any record status); ``last_imported_at`` is the newest stored fetch time (ISO-8601) or null.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started** | **boolean** |  | [optional] [default to false]
**last_imported_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { CruxImportStatusResponse } from 'flowhunt';

const instance: CruxImportStatusResponse = {
    started,
    last_imported_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
