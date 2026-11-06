# LinkedInMoversResponse

Carry campaign-group changes between current and previous windows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**current_window** | [**LinkedInReportWindowResponse**](LinkedInReportWindowResponse.md) |  | [default to undefined]
**previous_window** | [**LinkedInReportWindowResponse**](LinkedInReportWindowResponse.md) |  | [default to undefined]
**rows** | [**Array&lt;LinkedInMoversRowResponse&gt;**](LinkedInMoversRowResponse.md) |  | [default to undefined]

## Example

```typescript
import { LinkedInMoversResponse } from 'flowhunt';

const instance: LinkedInMoversResponse = {
    filter_options,
    availability_reason,
    currency_code,
    current_window,
    previous_window,
    rows,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
