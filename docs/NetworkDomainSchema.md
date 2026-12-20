# NetworkDomainSchema

One domain of the partner network and who it belongs to now.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**domain** | **string** |  | [default to undefined]
**own** | **boolean** | One of the AmICited domain\&#39;s own hosts | [default to undefined]
**partners** | [**Array&lt;PartnerRefSchema&gt;**](PartnerRefSchema.md) | Partners offering the domain; it is drawn under the first | [optional] [default to undefined]
**scanned** | **boolean** | False for a domain added to a partner after the last scan | [default to undefined]
**profile** | [**DomainProfileSchema**](DomainProfileSchema.md) |  | [optional] [default to undefined]
**swaps_with_you** | **boolean** | The AmICited domain and this one link both ways | [optional] [default to false]
**risk** | [**LinkRiskSchema**](LinkRiskSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { NetworkDomainSchema } from 'flowhunt';

const instance: NetworkDomainSchema = {
    domain,
    own,
    partners,
    scanned,
    profile,
    swaps_with_you,
    risk,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
