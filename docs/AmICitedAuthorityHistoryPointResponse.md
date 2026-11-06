# AmICitedAuthorityHistoryPointResponse

One reading of the connected domain, on the day it was taken.  Only the days the vendor was actually asked. No carry-forward between them: a trend drawn through quarterly readings should show four points a year, not 365 copies of four numbers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**snapshot_date** | **string** |  | [default to undefined]
**authority_score** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAuthorityHistoryPointResponse } from 'flowhunt';

const instance: AmICitedAuthorityHistoryPointResponse = {
    snapshot_date,
    authority_score,
    referring_domains,
    backlinks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
