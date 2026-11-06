# FreshnessDirectoriesResponse

Per-host directory breakdowns for the comparison table.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**own_host** | **string** |  | [default to undefined]
**depth** | **number** |  | [optional] [default to undefined]
**path** | **string** |  | [optional] [default to undefined]
**hosts** | [**Array&lt;FreshnessHostDirectoriesSchema&gt;**](FreshnessHostDirectoriesSchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessDirectoriesResponse } from 'flowhunt';

const instance: FreshnessDirectoriesResponse = {
    own_host,
    depth,
    path,
    hosts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
