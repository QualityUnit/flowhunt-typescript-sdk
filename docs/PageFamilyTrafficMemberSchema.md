# PageFamilyTrafficMemberSchema

One page inside a family, its market and what it earned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**url_key** | **string** |  | [default to undefined]
**host** | **string** |  | [default to undefined]
**is_head** | **boolean** |  | [default to undefined]
**is_x_default** | **boolean** |  | [default to undefined]
**language** | **string** |  | [optional] [default to undefined]
**region** | **string** |  | [optional] [default to undefined]
**has_traffic_source** | **boolean** |  | [default to undefined]
**traffic** | [**PageTrafficTotalsSchema**](PageTrafficTotalsSchema.md) |  | [default to undefined]

## Example

```typescript
import { PageFamilyTrafficMemberSchema } from 'flowhunt';

const instance: PageFamilyTrafficMemberSchema = {
    url,
    url_key,
    host,
    is_head,
    is_x_default,
    language,
    region,
    has_traffic_source,
    traffic,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
