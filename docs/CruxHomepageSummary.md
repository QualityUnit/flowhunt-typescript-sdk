# CruxHomepageSummary

CrUX summary card for a tracked domain\'s homepage/origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**coverage** | **string** |  | [default to undefined]
**requested_url** | **string** |  | [default to undefined]
**normalized_origin** | **string** |  | [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**core_web_vitals_pass** | **boolean** |  | [optional] [default to undefined]
**metrics** | [**CruxHomepageMetrics**](CruxHomepageMetrics.md) |  | [default to undefined]
**collection_period** | **{ [key: string]: any; }** |  | [optional] [default to undefined]

## Example

```typescript
import { CruxHomepageSummary } from 'flowhunt';

const instance: CruxHomepageSummary = {
    status,
    coverage,
    requested_url,
    normalized_origin,
    score,
    core_web_vitals_pass,
    metrics,
    collection_period,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
