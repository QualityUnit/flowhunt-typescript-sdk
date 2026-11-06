# LinkedInFrequencyGroupResponse

Carry one campaign group\'s frequency history and latest signal.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**latest** | [**LinkedInFrequencyPointResponse**](LinkedInFrequencyPointResponse.md) |  | [default to undefined]
**series** | [**Array&lt;LinkedInFrequencyPointResponse&gt;**](LinkedInFrequencyPointResponse.md) |  | [default to undefined]
**signal** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInFrequencyGroupResponse } from 'flowhunt';

const instance: LinkedInFrequencyGroupResponse = {
    campaign_id,
    campaign_name,
    latest,
    series,
    signal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
