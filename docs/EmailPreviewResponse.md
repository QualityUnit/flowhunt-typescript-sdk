# EmailPreviewResponse

Exactly what a recipient would receive, without sending it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**from_email** | **string** |  | [default to undefined]
**to_emails** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**cc_emails** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**subject** | **string** |  | [default to undefined]
**html** | **string** |  | [default to undefined]
**item_count** | **number** |  | [optional] [default to 0]
**would_send** | **boolean** |  | [optional] [default to true]

## Example

```typescript
import { EmailPreviewResponse } from 'flowhunt';

const instance: EmailPreviewResponse = {
    from_email,
    to_emails,
    cc_emails,
    subject,
    html,
    item_count,
    would_send,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
