# AmICitedProviderCitationRateResponse

How often one assistant cited us for this query\'s prompts.  ``rate`` and its interval are null below the run floor. The counts are still given: \"cited in 0 of 3 runs\" is honest, \"0%\" is not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **string** |  | [default to undefined]
**runs** | **number** |  | [default to undefined]
**cited_runs** | **number** |  | [default to undefined]
**rate** | **number** |  | [optional] [default to undefined]
**rate_low** | **number** |  | [optional] [default to undefined]
**rate_high** | **number** |  | [optional] [default to undefined]
**sufficient_runs** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedProviderCitationRateResponse } from 'flowhunt';

const instance: AmICitedProviderCitationRateResponse = {
    provider,
    runs,
    cited_runs,
    rate,
    rate_low,
    rate_high,
    sufficient_runs,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
