# GSCIndexCoverageResponse

Index coverage across the property\'s busiest pages, and what is left.  ``pending`` is how many of the listed pages still carry no verdict, so the caller can invite another pass instead of presenting a partial sample as a complete one.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**Array&lt;GSCIndexCoverageItemResponse&gt;**](GSCIndexCoverageItemResponse.md) |  | [default to undefined]
**pending** | **number** |  | [default to undefined]
**inspected_now** | **number** |  | [default to undefined]

## Example

```typescript
import { GSCIndexCoverageResponse } from 'flowhunt';

const instance: GSCIndexCoverageResponse = {
    items,
    pending,
    inspected_now,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
