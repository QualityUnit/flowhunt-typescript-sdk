# AmICitedCitedPageChange

A content change on a cited competitor page, between two measurements.  The page is re-checked about monthly, so the change happened after ``previous_measured_at`` and on or before ``measured_at``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**previous_measured_at** | **string** |  | [default to undefined]
**measured_at** | **string** |  | [default to undefined]
**signals** | [**Array&lt;AmICitedCitedPageSignalChange&gt;**](AmICitedCitedPageSignalChange.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedCitedPageChange } from 'flowhunt';

const instance: AmICitedCitedPageChange = {
    url,
    previous_measured_at,
    measured_at,
    signals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
