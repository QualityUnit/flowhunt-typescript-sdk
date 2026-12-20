# LinkTargetImpactResponse

A priority page\'s organic traffic and position beside its links.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**start_day** | **string** |  | [default to undefined]
**end_day** | **string** |  | [default to undefined]
**points** | [**Array&lt;LinkImpactPointSchema&gt;**](LinkImpactPointSchema.md) |  | [default to undefined]
**links** | [**Array&lt;LinkImpactLinkSchema&gt;**](LinkImpactLinkSchema.md) |  | [default to undefined]

## Example

```typescript
import { LinkTargetImpactResponse } from 'flowhunt';

const instance: LinkTargetImpactResponse = {
    target_id,
    url,
    start_day,
    end_day,
    points,
    links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
