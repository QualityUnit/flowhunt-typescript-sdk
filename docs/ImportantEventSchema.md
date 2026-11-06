# ImportantEventSchema

One holiday or Google Search status record, normalized to one shape.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**event_key** | **string** |  | [default to undefined]
**revision_key** | **string** |  | [default to undefined]
**source** | [**ImportantEventSource**](ImportantEventSource.md) |  | [default to undefined]
**source_url** | **string** |  | [default to undefined]
**kind** | [**ImportantEventKind**](ImportantEventKind.md) |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**country_code** | **string** |  | [default to undefined]
**subdivision_codes** | **Array&lt;string&gt;** |  | [default to undefined]
**holiday_types** | **Array&lt;string&gt;** |  | [default to undefined]
**national_holiday** | **boolean** |  | [default to undefined]
**source_begin_at** | **string** |  | [default to undefined]
**source_end_at** | **string** |  | [default to undefined]
**provider_modified_at** | **string** |  | [default to undefined]
**owner** | **string** |  | [default to undefined]

## Example

```typescript
import { ImportantEventSchema } from 'flowhunt';

const instance: ImportantEventSchema = {
    event_key,
    revision_key,
    source,
    source_url,
    kind,
    name,
    start_date,
    end_date,
    country_code,
    subdivision_codes,
    holiday_types,
    national_holiday,
    source_begin_at,
    source_end_at,
    provider_modified_at,
    owner,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
