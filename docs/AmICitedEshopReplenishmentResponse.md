# AmICitedEshopReplenishmentResponse

The ranked, capped replenishment worklist.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**candidates** | [**Array&lt;AmICitedEshopReplenishmentCandidate&gt;**](AmICitedEshopReplenishmentCandidate.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**eligible_total** | **number** | How many customer x product pairs were due before the cap was applied. | [default to undefined]
**cut** | **number** | How many of them did not make this response -- zero when everyone due fit inside the cap. Stated so a capped list is never read as the whole one. | [default to undefined]
**max_candidates** | **number** | The cap this response was cut to. | [default to undefined]

## Example

```typescript
import { AmICitedEshopReplenishmentResponse } from 'flowhunt';

const instance: AmICitedEshopReplenishmentResponse = {
    candidates,
    currency_code,
    eligible_total,
    cut,
    max_candidates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
