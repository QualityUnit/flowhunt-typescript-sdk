# CmsWriteResponse

What the CMS now holds after a create or publish.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**external_id** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**edit_url** | **string** |  | [optional] [default to undefined]
**images_offloaded** | **number** |  | [optional] [default to 0]
**warnings** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { CmsWriteResponse } from 'flowhunt';

const instance: CmsWriteResponse = {
    external_id,
    status,
    url,
    edit_url,
    images_offloaded,
    warnings,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
