# PartnerNetworkResponse

The stored partner network scan, grouped by today\'s partners.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**state** | **string** |  | [default to undefined]
**fetched_at** | **string** |  | [optional] [default to undefined]
**domains** | [**Array&lt;NetworkDomainSchema&gt;**](NetworkDomainSchema.md) |  | [optional] [default to undefined]
**links** | [**Array&lt;NetworkLinkSchema&gt;**](NetworkLinkSchema.md) |  | [optional] [default to undefined]
**partner_links** | [**Array&lt;PartnerNetworkLinkSchema&gt;**](PartnerNetworkLinkSchema.md) |  | [optional] [default to undefined]
**clusters** | [**Array&lt;LinkClusterSchema&gt;**](LinkClusterSchema.md) |  | [optional] [default to undefined]
**swap_share** | [**SwapShareSchema**](SwapShareSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { PartnerNetworkResponse } from 'flowhunt';

const instance: PartnerNetworkResponse = {
    state,
    fetched_at,
    domains,
    links,
    partner_links,
    clusters,
    swap_share,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
