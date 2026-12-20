# IssueScanLabPage

One page\'s Lighthouse lab result.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**status** | **string** |  | [optional] [default to StatusEnum_Pending]
**performance** | **number** |  | [optional] [default to undefined]
**accessibility** | **number** |  | [optional] [default to undefined]
**best_practices** | **number** |  | [optional] [default to undefined]
**seo** | **number** |  | [optional] [default to undefined]
**lcp_ms** | **number** |  | [optional] [default to undefined]
**cls** | **number** |  | [optional] [default to undefined]
**tbt_ms** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { IssueScanLabPage } from 'flowhunt';

const instance: IssueScanLabPage = {
    url,
    status,
    performance,
    accessibility,
    best_practices,
    seo,
    lcp_ms,
    cls,
    tbt_ms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
