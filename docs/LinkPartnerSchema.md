# LinkPartnerSchema

One link partner with the links the workspace has from them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**partner_id** | **string** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**email** | **string** |  | [optional] [default to undefined]
**company** | **string** |  | [optional] [default to undefined]
**website** | **string** |  | [optional] [default to undefined]
**linkedin** | **string** |  | [optional] [default to undefined]
**x** | **string** |  | [optional] [default to undefined]
**phone** | **string** |  | [optional] [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**offered_domains** | [**Array&lt;LinkPartnerOfferedDomainSchema&gt;**](LinkPartnerOfferedDomainSchema.md) |  | [optional] [default to undefined]
**offered_domain_count** | **number** |  | [optional] [default to 0]
**total_links** | **number** |  | [optional] [default to 0]
**active_links** | **number** |  | [optional] [default to 0]
**stage** | [**LinkPartnerStage**](LinkPartnerStage.md) |  | [optional] [default to undefined]
**next_follow_up_on** | **string** |  | [optional] [default to undefined]
**follow_up_due** | **boolean** | The follow-up date is today or has passed | [optional] [default to false]
**economics** | [**LinkPartnerEconomicsSchema**](LinkPartnerEconomicsSchema.md) |  | [optional] [default to undefined]
**is_public** | **boolean** | A user\&#39;s public profile every AmICited user sees, not the workspace\&#39;s own partner | [optional] [default to false]
**owned_by_me** | **boolean** | The public profile is the caller\&#39;s own, so they may change it | [optional] [default to false]
**published** | **boolean** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkPartnerSchema } from 'flowhunt';

const instance: LinkPartnerSchema = {
    partner_id,
    name,
    email,
    company,
    website,
    linkedin,
    x,
    phone,
    note,
    offered_domains,
    offered_domain_count,
    total_links,
    active_links,
    stage,
    next_follow_up_on,
    follow_up_due,
    economics,
    is_public,
    owned_by_me,
    published,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
