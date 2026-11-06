# AmICitedFanOutGenerateResponse

Response payload acknowledging a queued fan-out generation request.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**prompt_id** | **string** |  | [default to undefined]
**regenerate** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedFanOutGenerateResponse } from 'flowhunt';

const instance: AmICitedFanOutGenerateResponse = {
    status,
    prompt_id,
    regenerate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
