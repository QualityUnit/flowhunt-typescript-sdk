# LinkedInFrequencyResponse

Carry rolling account and campaign-group LinkedIn frequency.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**window_days** | **number** |  | [default to undefined]
**account** | [**LinkedInFrequencyAccountResponse**](LinkedInFrequencyAccountResponse.md) |  | [default to undefined]
**groups** | [**Array&lt;LinkedInFrequencyGroupResponse&gt;**](LinkedInFrequencyGroupResponse.md) |  | [default to undefined]
**thresholds** | [**LinkedInFrequencyThresholdsResponse**](LinkedInFrequencyThresholdsResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInFrequencyResponse } from 'flowhunt';

const instance: LinkedInFrequencyResponse = {
    filter_options,
    availability_reason,
    window_days,
    account,
    groups,
    thresholds,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
