# AmICitedPromptExportCsvRequest

Request body to start an async CSV export of a domain\'s tracked prompts.  The optional filters mirror the dashboard\'s Tracked Prompts view so the export contains exactly the rows the user is looking at (no filter = the whole domain, capped server-side). ``search`` is bounded like the list route to keep the DB ``ILIKE`` cheap.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain_id** | **string** | AmICited domain ID | [default to undefined]
**tag_id** | **string** |  | [optional] [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**search** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPromptExportCsvRequest } from 'flowhunt';

const instance: AmICitedPromptExportCsvRequest = {
    domain_id,
    tag_id,
    country,
    search,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
