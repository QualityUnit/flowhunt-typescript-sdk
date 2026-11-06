# SiteHealthPageSchema

One sampled page\'s fetch result, independent of which checks it fed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**section** | **string** |  | [default to undefined]
**status_code** | **number** |  | [optional] [default to undefined]
**final_url** | **string** |  | [optional] [default to undefined]
**redirect_hops** | **number** |  | [optional] [default to 0]
**ttfb_ms** | **number** |  | [optional] [default to undefined]
**response_ms** | **number** |  | [optional] [default to undefined]
**bytes** | **number** |  | [optional] [default to undefined]
**issue_codes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**note_codes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteHealthPageSchema } from 'flowhunt';

const instance: SiteHealthPageSchema = {
    url,
    section,
    status_code,
    final_url,
    redirect_hops,
    ttfb_ms,
    response_ms,
    bytes,
    issue_codes,
    note_codes,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
