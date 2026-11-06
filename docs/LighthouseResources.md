# LighthouseResources

Total and per-kind resources loaded by the page.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total_bytes** | **number** |  | [optional] [default to undefined]
**total_requests** | **number** |  | [optional] [default to undefined]
**by_type** | [**Array&lt;LighthouseResourceType&gt;**](LighthouseResourceType.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LighthouseResources } from 'flowhunt';

const instance: LighthouseResources = {
    total_bytes,
    total_requests,
    by_type,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
