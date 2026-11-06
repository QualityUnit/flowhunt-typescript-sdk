# OverviewFlagResponse

Serialize one stable, actionable attention signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **string** |  | [default to undefined]
**severity** | [**FlagSeverity**](FlagSeverity.md) |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**detail** | **string** |  | [optional] [default to undefined]
**destination** | [**OverviewDestinationResponse**](OverviewDestinationResponse.md) |  | [default to undefined]
**current_clicks** | **number** |  | [optional] [default to undefined]
**previous_clicks** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { OverviewFlagResponse } from 'flowhunt';

const instance: OverviewFlagResponse = {
    code,
    severity,
    title,
    detail,
    destination,
    current_clicks,
    previous_clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
