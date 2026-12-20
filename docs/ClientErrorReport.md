# ClientErrorReport

A frontend render crash reported by the signed-in user\'s browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**boundary** | **string** | Which error boundary caught the crash. | [default to undefined]
**message** | **string** |  | [default to undefined]
**digest** | **string** |  | [optional] [default to undefined]
**path** | **string** |  | [default to undefined]
**document_lang** | **string** |  | [optional] [default to undefined]
**browser_lang** | **string** |  | [optional] [default to undefined]
**translated** | **boolean** | Whether the browser had translated the page. | [optional] [default to false]

## Example

```typescript
import { ClientErrorReport } from 'flowhunt';

const instance: ClientErrorReport = {
    boundary,
    message,
    digest,
    path,
    document_lang,
    browser_lang,
    translated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
