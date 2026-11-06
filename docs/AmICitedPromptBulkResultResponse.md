# AmICitedPromptBulkResultResponse

Response payload for a bulk prompt mutation (delete / tag).  ``count`` is the number of prompts actually affected — ids that did not exist under the workspace + domain are ignored and not counted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**count** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedPromptBulkResultResponse } from 'flowhunt';

const instance: AmICitedPromptBulkResultResponse = {
    count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
