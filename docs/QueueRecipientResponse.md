# QueueRecipientResponse

One pending recipient behind a queue row, with their own schedule.  Everything but the count is nullable: the queue can outlive the account, and a vanished recipient has no address and no cadence to report.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**user_id** | **string** |  | [default to undefined]
**email** | **string** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**pending_count** | **number** |  | [optional] [default to 0]
**frequency** | **string** |  | [optional] [default to undefined]
**next_send_at** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { QueueRecipientResponse } from 'flowhunt';

const instance: QueueRecipientResponse = {
    user_id,
    email,
    name,
    pending_count,
    frequency,
    next_send_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
