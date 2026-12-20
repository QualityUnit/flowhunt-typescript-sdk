# PartnerNetworkLinkSchema

Domain links rolled up to the partners owning both ends.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_partner_id** | **string** |  | [optional] [default to undefined]
**target_partner_id** | **string** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [default to undefined]
**nofollow** | **number** |  | [optional] [default to 0]
**domain_links** | **number** | Domain pairs behind this partner link | [default to undefined]
**reciprocal** | **boolean** |  | [default to undefined]

## Example

```typescript
import { PartnerNetworkLinkSchema } from 'flowhunt';

const instance: PartnerNetworkLinkSchema = {
    source_partner_id,
    target_partner_id,
    backlinks,
    nofollow,
    domain_links,
    reciprocal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
