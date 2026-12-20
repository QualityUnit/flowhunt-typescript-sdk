# AmICitedIssueStatusRequest

The new state of an issue and/or the chat session working on it.  ``session_id`` null unlinks the session; leaving it out keeps the link.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | [**IssueStatus**](IssueStatus.md) |  | [optional] [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIssueStatusRequest } from 'flowhunt';

const instance: AmICitedIssueStatusRequest = {
    status,
    session_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
