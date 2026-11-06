# AmICitedQueryCoverageResponse

One page of per-page coverage rows, with the window\'s own totals.  The totals are the summary\'s, carried on the same response rather than fetched beside it: a header stating one window\'s coverage above a table read over another is the defect this report is about.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedQueryCoverageDateRangeResponse**](AmICitedQueryCoverageDateRangeResponse.md) |  | [default to undefined]
**platforms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**coverage** | [**Array&lt;AmICitedPlatformCoverageResponse&gt;**](AmICitedPlatformCoverageResponse.md) |  | [optional] [default to undefined]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**directory** | **string** |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedQueryCoverageRowResponse&gt;**](AmICitedQueryCoverageRowResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { AmICitedQueryCoverageResponse } from 'flowhunt';

const instance: AmICitedQueryCoverageResponse = {
    date_range,
    platforms,
    coverage,
    warnings,
    directory,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
