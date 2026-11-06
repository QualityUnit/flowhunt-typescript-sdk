# AmICitedWebDataHealthCheckResponse

One latest daily check execution retained in history.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**check_date** | **string** |  | [default to undefined]
**check_name** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**observed** | **number** |  | [default to undefined]
**expected** | **number** |  | [default to undefined]
**delta** | **number** |  | [default to undefined]
**tolerance** | **number** |  | [default to undefined]
**detail** | **string** |  | [default to undefined]
**checked_at** | **string** |  | [default to undefined]
**stale** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedWebDataHealthCheckResponse } from 'flowhunt';

const instance: AmICitedWebDataHealthCheckResponse = {
    check_date,
    check_name,
    status,
    observed,
    expected,
    delta,
    tolerance,
    detail,
    checked_at,
    stale,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
