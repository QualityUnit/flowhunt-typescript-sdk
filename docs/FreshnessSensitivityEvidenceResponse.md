# FreshnessSensitivityEvidenceResponse

Evidence supporting a prompt freshness-sensitivity measurement.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**top_urls** | **number** |  | [default to undefined]
**dated_urls** | **number** |  | [default to undefined]
**fresh_urls** | **number** |  | [default to undefined]
**old_urls** | **number** |  | [default to undefined]
**unknown_urls** | **number** |  | [default to undefined]
**coverage** | **number** |  | [optional] [default to undefined]
**source_at** | **string** |  | [optional] [default to undefined]
**computed_at** | **string** |  | [default to undefined]
**algorithm_version** | **number** |  | [default to undefined]

## Example

```typescript
import { FreshnessSensitivityEvidenceResponse } from 'flowhunt';

const instance: FreshnessSensitivityEvidenceResponse = {
    top_urls,
    dated_urls,
    fresh_urls,
    old_urls,
    unknown_urls,
    coverage,
    source_at,
    computed_at,
    algorithm_version,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
