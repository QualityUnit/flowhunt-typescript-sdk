# CannibalizationQueryResponse

One query with competing URLs and leader changes.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**query** | **string** |  | [default to undefined]
**total_impressions** | **number** |  | [default to undefined]
**flipped** | **boolean** |  | [default to undefined]
**flip_count** | **number** |  | [default to undefined]
**urls** | [**Array&lt;CannibalizationUrlResponse&gt;**](CannibalizationUrlResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CannibalizationQueryResponse } from 'flowhunt';

const instance: CannibalizationQueryResponse = {
    query,
    total_impressions,
    flipped,
    flip_count,
    urls,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
