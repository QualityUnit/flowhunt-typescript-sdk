# AmICitedImportantEventProfileResponse

Saved markets and alert configuration for one domain.  Never a 404: a domain that has not saved a profile yet returns the empty default (no countries, alerts disabled).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**country_codes** | **Array&lt;string&gt;** |  | [default to undefined]
**subdivision_codes** | **Array&lt;string&gt;** |  | [default to undefined]
**holiday_types** | **Array&lt;string&gt;** |  | [default to undefined]
**alerts_enabled** | **boolean** |  | [default to undefined]
**lead_days** | **Array&lt;number&gt;** |  | [default to undefined]
**include_curated** | **boolean** |  | [default to undefined]
**timezone** | **string** |  | [default to undefined]
**send_hour** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedImportantEventProfileResponse } from 'flowhunt';

const instance: AmICitedImportantEventProfileResponse = {
    workspace_id,
    domain_id,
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
