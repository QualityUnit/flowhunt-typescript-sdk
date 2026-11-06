# SendLaunchResponse

A launched send. Its emails go out in the background.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible** | [**Array&lt;SendRecipientResponse&gt;**](SendRecipientResponse.md) |  | [optional] [default to undefined]
**skipped** | [**Array&lt;SendSkippedResponse&gt;**](SendSkippedResponse.md) |  | [optional] [default to undefined]
**eligible_count** | **number** |  | [optional] [default to 0]
**skipped_count** | **number** |  | [optional] [default to 0]
**send_id** | **string** |  | [default to undefined]

## Example

```typescript
import { SendLaunchResponse } from 'flowhunt';

const instance: SendLaunchResponse = {
    eligible,
    skipped,
    eligible_count,
    skipped_count,
    send_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
