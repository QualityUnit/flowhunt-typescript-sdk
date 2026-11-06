# MmmSourceMetadataResponse

Represent MmmSourceMetadataResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**outcomes** | [**Array&lt;MmmSourceOutcomeResponse&gt;**](MmmSourceOutcomeResponse.md) |  | [default to undefined]
**channels** | [**Array&lt;MmmSourceChannelResponse&gt;**](MmmSourceChannelResponse.md) |  | [default to undefined]
**custom_costs_available** | **boolean** |  | [default to undefined]
**custom_costs** | [**Array&lt;MmmCustomCostSourceResponse&gt;**](MmmCustomCostSourceResponse.md) |  | [optional] [default to undefined]
**marketing_channels** | [**Array&lt;MmmMarketingChannelSourceResponse&gt;**](MmmMarketingChannelSourceResponse.md) |  | [optional] [default to undefined]
**organic_channel_keys** | [**Array&lt;MmmOrganicChannelKeyResponse&gt;**](MmmOrganicChannelKeyResponse.md) |  | [optional] [default to undefined]
**connections** | [**Array&lt;MmmSourceConnectionResponse&gt;**](MmmSourceConnectionResponse.md) |  | [optional] [default to undefined]
**conversions** | [**Array&lt;MmmConversionSourceResponse&gt;**](MmmConversionSourceResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmSourceMetadataResponse } from 'flowhunt';

const instance: MmmSourceMetadataResponse = {
    outcomes,
    channels,
    custom_costs_available,
    custom_costs,
    marketing_channels,
    organic_channel_keys,
    connections,
    conversions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
