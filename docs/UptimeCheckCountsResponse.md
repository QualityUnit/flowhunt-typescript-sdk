# UptimeCheckCountsResponse

Per-monitor check counts over the last 24h, keyed by monitor id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**counts** | **{ [key: string]: number; }** |  | [optional] [default to undefined]
**failures** | **{ [key: string]: number; }** |  | [optional] [default to undefined]

## Example

```typescript
import { UptimeCheckCountsResponse } from 'flowhunt';

const instance: UptimeCheckCountsResponse = {
    counts,
    failures,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
