# AmICitedCtrGapSegmentResponse

The segment one row\'s expectation was taken from, and its sample size.  Without it the expected CTR is an unattributable number: a rate fitted on one directory\'s own traffic and one fitted on the whole site look identical once rendered, and fitting per segment is pointless if the reader cannot tell which they got.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**level** | **string** |  | [default to undefined]
**platform** | **string** |  | [optional] [default to undefined]
**country** | **string** |  | [optional] [default to undefined]
**device** | **string** |  | [optional] [default to undefined]
**directory** | **string** |  | [optional] [default to undefined]
**sample_impressions** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedCtrGapSegmentResponse } from 'flowhunt';

const instance: AmICitedCtrGapSegmentResponse = {
    level,
    platform,
    country,
    device,
    directory,
    sample_impressions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
