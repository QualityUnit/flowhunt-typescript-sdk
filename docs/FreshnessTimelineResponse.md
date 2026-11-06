# FreshnessTimelineResponse

The day-by-day churn timeline for a domain and its competitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **string** |  | [default to undefined]
**hosts** | **Array&lt;string&gt;** |  | [default to undefined]
**days** | **number** |  | [default to undefined]
**since** | **string** |  | [default to undefined]
**until** | **string** |  | [default to undefined]
**rows** | [**Array&lt;FreshnessDaySchema&gt;**](FreshnessDaySchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessTimelineResponse } from 'flowhunt';

const instance: FreshnessTimelineResponse = {
    own_host,
    hosts,
    days,
    since,
    until,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
