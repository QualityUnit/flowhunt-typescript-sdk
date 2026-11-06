# LinkedInPacingResponse

Carry selected-window monthly LinkedIn spend pace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**months** | [**Array&lt;LinkedInPacingMonthResponse&gt;**](LinkedInPacingMonthResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInPacingResponse } from 'flowhunt';

const instance: LinkedInPacingResponse = {
    filter_options,
    availability_reason,
    currency_code,
    months,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
