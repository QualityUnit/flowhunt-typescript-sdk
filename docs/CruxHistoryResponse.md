# CruxHistoryResponse

Response for the live CrUX History API timeline of a domain\'s homepage/origin.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**coverage** | **string** |  | [default to undefined]
**target** | **string** |  | [optional] [default to undefined]
**collection_periods** | **Array&lt;{ [key: string]: any; } | null&gt;** |  | [optional] [default to undefined]
**series** | **{ [key: string]: Array&lt;AvgPositionsValue&gt;; }** |  | [optional] [default to undefined]

## Example

```typescript
import { CruxHistoryResponse } from 'flowhunt';

const instance: CruxHistoryResponse = {
    status,
    coverage,
    target,
    collection_periods,
    series,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
