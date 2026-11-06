# AmICitedAlertChannels

Configured digest destinations; no caller-supplied URLs are accepted.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**in_app** | **boolean** |  | [optional] [default to true]
**email** | **boolean** |  | [optional] [default to true]
**slack** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedAlertChannels } from 'flowhunt';

const instance: AmICitedAlertChannels = {
    in_app,
    email,
    slack,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
