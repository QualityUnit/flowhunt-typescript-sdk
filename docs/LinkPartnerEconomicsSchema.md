# LinkPartnerEconomicsSchema

Spend per currency and how many links lasted 90 days (#11252).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**mature_links** | **number** |  | [optional] [default to 0]
**mature_live_links** | **number** |  | [optional] [default to 0]
**survival_rate** | **number** |  | [optional] [default to undefined]
**spend** | [**Array&lt;LinkPartnerSpendSchema&gt;**](LinkPartnerSpendSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkPartnerEconomicsSchema } from 'flowhunt';

const instance: LinkPartnerEconomicsSchema = {
    mature_links,
    mature_live_links,
    survival_rate,
    spend,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
