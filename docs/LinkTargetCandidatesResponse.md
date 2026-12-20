# LinkTargetCandidatesResponse

Proposed priority pages from recent organic, paid and analytics data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**has_organic_source** | **boolean** | False when no organic search source is connected | [default to undefined]
**window_days** | **number** |  | [default to undefined]
**candidates** | [**Array&lt;LinkTargetCandidateSchema&gt;**](LinkTargetCandidateSchema.md) |  | [default to undefined]

## Example

```typescript
import { LinkTargetCandidatesResponse } from 'flowhunt';

const instance: LinkTargetCandidatesResponse = {
    has_organic_source,
    window_days,
    candidates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
