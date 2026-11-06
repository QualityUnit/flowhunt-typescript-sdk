# AmICitedImportantEventProfileUpdateRequest

Saved markets and alert configuration for one domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**country_codes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**subdivision_codes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**holiday_types** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**alerts_enabled** | **boolean** |  | [optional] [default to false]
**lead_days** | **Array&lt;number&gt;** |  | [optional] [default to undefined]
**include_curated** | **boolean** |  | [optional] [default to true]
**timezone** | **string** |  | [optional] [default to 'Europe/Bratislava']
**send_hour** | **number** |  | [optional] [default to 9]

## Example

```typescript
import { AmICitedImportantEventProfileUpdateRequest } from 'flowhunt';

const instance: AmICitedImportantEventProfileUpdateRequest = {
    country_codes,
    subdivision_codes,
    holiday_types,
    alerts_enabled,
    lead_days,
    include_curated,
    timezone,
    send_hour,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
