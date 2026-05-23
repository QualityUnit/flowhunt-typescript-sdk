# ProjectIssueCommentCreate


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**text** | **string** | The comment body the user wants to attach to the issue. | [default to undefined]
**reopen** | **boolean** | If true, also move the issue back to \&#39;open\&#39; and record the comment id so the next task run focuses on this feedback. | [optional] [default to false]

## Example

```typescript
import { ProjectIssueCommentCreate } from 'flowhunt';

const instance: ProjectIssueCommentCreate = {
    text,
    reopen,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
