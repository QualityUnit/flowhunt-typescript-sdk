# RecentCheckSchema

One row of the recent-checks feed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**checked_at** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**response_time_ms** | **number** |  | [optional] [default to undefined]
**response_bytes** | **number** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**in_maintenance** | **boolean** |  | [optional] [default to false]
**response_headers** | **{ [key: string]: string; }** |  | [optional] [default to undefined]
**body_excerpt** | **string** |  | [optional] [default to undefined]
**step_results** | **Array&lt;{ [key: string]: any; }&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { RecentCheckSchema } from 'flowhunt';

const instance: RecentCheckSchema = {
    checked_at,
    status,
    status_code,
    response_time_ms,
    response_bytes,
    error,
    in_maintenance,
    response_headers,
    body_excerpt,
    step_results,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
