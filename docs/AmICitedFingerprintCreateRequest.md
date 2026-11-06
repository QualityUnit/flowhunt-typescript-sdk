# AmICitedFingerprintCreateRequest

Request schema to create a new fingerprint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**provider** | **string** |  | [default to undefined]
**fingerprint** | **{ [key: string]: any; }** |  | [default to undefined]
**user_agent** | **string** |  | [optional] [default to undefined]
**accept_language** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedFingerprintCreateRequest } from 'flowhunt';

const instance: AmICitedFingerprintCreateRequest = {
    provider,
    fingerprint,
    user_agent,
    accept_language,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
