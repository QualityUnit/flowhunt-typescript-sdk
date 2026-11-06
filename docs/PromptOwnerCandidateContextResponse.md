# PromptOwnerCandidateContextResponse

Scope and availability diagnostics for organic owner recommendations.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**PromptOwnerCandidateDateRangeResponse**](PromptOwnerCandidateDateRangeResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**organic_data_status** | **string** |  | [default to undefined]
**evidence_truncated** | **boolean** |  | [optional] [default to false]
**semantic_pages_status** | **string** |  | [default to undefined]

## Example

```typescript
import { PromptOwnerCandidateContextResponse } from 'flowhunt';

const instance: PromptOwnerCandidateContextResponse = {
    date_range,
    platforms,
    organic_data_status,
    evidence_truncated,
    semantic_pages_status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
