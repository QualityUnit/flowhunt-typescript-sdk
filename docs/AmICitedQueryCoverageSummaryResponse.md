# AmICitedQueryCoverageSummaryResponse

The window\'s per-engine coverage, for a report header\'s one sentence.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQueryCoverageDateRangeResponse**](AmICitedQueryCoverageDateRangeResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**coverage** | [**Array&lt;AmICitedPlatformCoverageResponse&gt;**](AmICitedPlatformCoverageResponse.md) |  | [optional] [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedQueryCoverageSummaryResponse } from 'flowhunt';

const instance: AmICitedQueryCoverageSummaryResponse = {
    date_range,
    platforms,
    coverage,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
