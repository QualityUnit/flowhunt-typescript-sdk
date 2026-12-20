# LinkRiskSchema

Whether a domain is safe to take links from, and why (#11271).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **string** |  | [default to undefined]
**reasons** | [**Array&lt;LinkRiskReasonSchema&gt;**](LinkRiskReasonSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { LinkRiskSchema } from 'flowhunt';

const instance: LinkRiskSchema = {
    level,
    reasons,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
