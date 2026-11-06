# BacklinkTrafficItemSchema

One backlink\'s organic series and the day its link went live.  ``points`` is empty when the domain has no organic source connected, which a reader must not confuse with a page that earned nothing.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**created_on** | **string** |  | [default to undefined]
**start_day** | **string** |  | [default to undefined]
**end_day** | **string** |  | [default to undefined]
**points** | [**Array&lt;BacklinkTrafficPointSchema&gt;**](BacklinkTrafficPointSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkTrafficItemSchema } from 'flowhunt';

const instance: BacklinkTrafficItemSchema = {
    backlink_id,
    destination_url,
    created_on,
    start_day,
    end_day,
    points,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
