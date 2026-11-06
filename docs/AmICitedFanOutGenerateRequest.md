# AmICitedFanOutGenerateRequest

Request body to (re)generate a prompt\'s fan-out queries.  ``regenerate=False`` (the default) is a no-op when the prompt already has fan-out; ``regenerate=True`` drops it and rebuilds from the latest data.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**regenerate** | **boolean** | Drop existing fan-out and rebuild from the latest data | [optional] [default to false]

## Example

```typescript
import { AmICitedFanOutGenerateRequest } from 'flowhunt';

const instance: AmICitedFanOutGenerateRequest = {
    regenerate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
