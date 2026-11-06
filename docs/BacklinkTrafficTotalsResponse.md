# BacklinkTrafficTotalsResponse

Organic totals for every backlink of a domain over the recent window.  A backlink the warehouse reported nothing for is absent rather than zero, so the table can tell \"no data\" from \"no clicks\".

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | **number** |  | [default to undefined]
**items** | [**Array&lt;BacklinkTrafficTotalsItemSchema&gt;**](BacklinkTrafficTotalsItemSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkTrafficTotalsResponse } from 'flowhunt';

const instance: BacklinkTrafficTotalsResponse = {
    days,
    items,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
