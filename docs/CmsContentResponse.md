# CmsContentResponse

One page, post, product or collection with its raw markup.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**content_type** | [**LinkResourceType**](LinkResourceType.md) |  | [default to undefined]
**external_id** | **string** |  | [default to undefined]
**path** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**html** | **string** |  | [default to undefined]
**chars** | **number** | Length of the full markup before truncation. | [default to undefined]
**truncated** | **boolean** | True when &#x60;html&#x60; was cut to fit. | [default to undefined]

## Example

```typescript
import { CmsContentResponse } from 'flowhunt';

const instance: CmsContentResponse = {
    content_type,
    external_id,
    path,
    title,
    html,
    chars,
    truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
