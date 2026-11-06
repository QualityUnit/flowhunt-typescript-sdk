# TlsCertificateSchema

TLS certificate details for the reviewed homepage.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expires_at** | **string** |  | [optional] [default to undefined]
**days_remaining** | **number** |  | [optional] [default to undefined]
**issuer** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { TlsCertificateSchema } from 'flowhunt';

const instance: TlsCertificateSchema = {
    expires_at,
    days_remaining,
    issuer,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
