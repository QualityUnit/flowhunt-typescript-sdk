# SendSummaryResponse

One past send and its deliveries counted by status.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**send_id** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**audience** | **{ [key: string]: any; }** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**counts** | **{ [key: string]: number; }** |  | [optional] [default to undefined]

## Example

```typescript
import { SendSummaryResponse } from 'flowhunt';

const instance: SendSummaryResponse = {
    send_id,
    title,
    audience,
    created_at,
    counts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
