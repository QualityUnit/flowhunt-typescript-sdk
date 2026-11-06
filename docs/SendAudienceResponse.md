# SendAudienceResponse

Who a send reaches and who it leaves out. Lists are capped, counts are not.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**eligible** | [**Array&lt;SendRecipientResponse&gt;**](SendRecipientResponse.md) |  | [optional] [default to undefined]
**skipped** | [**Array&lt;SendSkippedResponse&gt;**](SendSkippedResponse.md) |  | [optional] [default to undefined]
**eligible_count** | **number** |  | [optional] [default to 0]
**skipped_count** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { SendAudienceResponse } from 'flowhunt';

const instance: SendAudienceResponse = {
    eligible,
    skipped,
    eligible_count,
    skipped_count,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
