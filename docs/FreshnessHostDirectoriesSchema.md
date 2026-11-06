# FreshnessHostDirectoriesSchema

One host\'s directory breakdown at the requested depth.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**directories** | [**Array&lt;FreshnessDirectorySchema&gt;**](FreshnessDirectorySchema.md) |  | [default to undefined]

## Example

```typescript
import { FreshnessHostDirectoriesSchema } from 'flowhunt';

const instance: FreshnessHostDirectoriesSchema = {
    host,
    is_own_domain,
    directories,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
