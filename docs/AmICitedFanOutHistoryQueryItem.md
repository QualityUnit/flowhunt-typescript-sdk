# AmICitedFanOutHistoryQueryItem

One sub-query\'s life across the requested window.  ``presence`` is aligned index-for-index with the response\'s ``dates``, so a client renders the row without re-deriving the calendar.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query_text** | **string** |  | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [default to undefined]
**first_seen** | **string** |  | [optional] [default to undefined]
**last_seen** | **string** |  | [optional] [default to undefined]
**observations** | **number** |  | [default to undefined]
**days_seen** | **number** |  | [default to undefined]
**presence** | **Array&lt;boolean&gt;** |  | [default to undefined]
**status** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedFanOutHistoryQueryItem } from 'flowhunt';

const instance: AmICitedFanOutHistoryQueryItem = {
    query_text,
    providers,
    first_seen,
    last_seen,
    observations,
    days_seen,
    presence,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
