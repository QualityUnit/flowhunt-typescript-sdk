# AmICitedReportHealthResponse

Explicitly state whether affected figures may be presented.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**figures_available** | **boolean** |  | [default to undefined]
**failed_check_names** | **Array&lt;string&gt;** |  | [default to undefined]
**stale_check_names** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**detail** | **string** |  | [default to undefined]
**healthy_start** | **string** |  | [optional] [default to undefined]
**healthy_end** | **string** |  | [optional] [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**score_by_day** | [**Array&lt;AmICitedHealthScoreDayResponse&gt;**](AmICitedHealthScoreDayResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedReportHealthResponse } from 'flowhunt';

const instance: AmICitedReportHealthResponse = {
    status,
    figures_available,
    failed_check_names,
    stale_check_names,
    detail,
    healthy_start,
    healthy_end,
    score,
    score_by_day,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
