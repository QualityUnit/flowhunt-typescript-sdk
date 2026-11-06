# LinkedInAudienceResponse

Carry one selected LinkedIn audience pivot.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter_options** | [**LinkedInFilterOptionsResponse**](LinkedInFilterOptionsResponse.md) |  | [optional] [default to undefined]
**availability_reason** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**pivot** | **string** |  | [default to undefined]
**rows** | [**Array&lt;LinkedInAudienceRowResponse&gt;**](LinkedInAudienceRowResponse.md) |  | [default to undefined]
**totals** | [**LinkedInAudienceTotalsResponse**](LinkedInAudienceTotalsResponse.md) |  | [default to undefined]
**cost_note** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInAudienceResponse } from 'flowhunt';

const instance: LinkedInAudienceResponse = {
    filter_options,
    availability_reason,
    currency_code,
    pivot,
    rows,
    totals,
    cost_note,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
