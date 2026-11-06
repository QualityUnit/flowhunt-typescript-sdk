# AmICitedSetupStatusResponse

First-run \"account setup\" state for a workspace\'s AmICited section.  ``setting_up`` is True while the first-time user\'s prompts are still being scraped and no AI response has landed yet; the frontend shows a setup animation until it flips False (first response, or all prompts settled).

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**setting_up** | **boolean** |  | [default to undefined]
**has_first_response** | **boolean** |  | [default to undefined]
**prompts_total** | **number** |  | [default to undefined]
**prompts_in_flight** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedSetupStatusResponse } from 'flowhunt';

const instance: AmICitedSetupStatusResponse = {
    setting_up,
    has_first_response,
    prompts_total,
    prompts_in_flight,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
