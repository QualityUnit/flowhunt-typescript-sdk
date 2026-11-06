# AmICitedDirectoryTreeResponse

One level of a domain\'s directory tree.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date_range** | [**AmICitedDirectoryDateRangeResponse**](AmICitedDirectoryDateRangeResponse.md) |  | [default to undefined]
**comparison_date_range** | [**AmICitedDirectoryDateRangeResponse**](AmICitedDirectoryDateRangeResponse.md) |  | [optional] [default to undefined]
**items** | [**Array&lt;AmICitedDirectoryNodeResponse&gt;**](AmICitedDirectoryNodeResponse.md) |  | [optional] [default to undefined]
**total** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedDirectoryTreeResponse } from 'flowhunt';

const instance: AmICitedDirectoryTreeResponse = {
    date_range,
    comparison_date_range,
    items,
    total,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
