# TechnicalHealthSchema

Latest SSL / DNS / domain-registration snapshot for a monitor.  An empty ``domain_expires_at`` has two readings and the two flags tell them apart. ``domain_registration_data_available`` False means the registry publishes nothing over RDAP. ``domain_not_found`` True means the registry does publish and has no record of this host, so the host is unregistered or misspelled. Both default to the pre-existing reading so snapshots stored before the flags existed keep their meaning.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**checked_at** | **string** |  | [default to undefined]
**ssl_ok** | **boolean** |  | [optional] [default to undefined]
**ssl_expires_at** | **string** |  | [optional] [default to undefined]
**ssl_days_remaining** | **number** |  | [optional] [default to undefined]
**ssl_issuer** | **string** |  | [optional] [default to undefined]
**ssl_error** | **string** |  | [optional] [default to undefined]
**dns_ok** | **boolean** |  | [optional] [default to undefined]
**dns_addresses** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**dns_error** | **string** |  | [optional] [default to undefined]
**domain_expires_at** | **string** |  | [optional] [default to undefined]
**domain_days_remaining** | **number** |  | [optional] [default to undefined]
**domain_registrar** | **string** |  | [optional] [default to undefined]
**domain_error** | **string** |  | [optional] [default to undefined]
**domain_registration_data_available** | **boolean** |  | [optional] [default to true]
**domain_not_found** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { TechnicalHealthSchema } from 'flowhunt';

const instance: TechnicalHealthSchema = {
    host,
    checked_at,
    ssl_ok,
    ssl_expires_at,
    ssl_days_remaining,
    ssl_issuer,
    ssl_error,
    dns_ok,
    dns_addresses,
    dns_error,
    domain_expires_at,
    domain_days_remaining,
    domain_registrar,
    domain_error,
    domain_registration_data_available,
    domain_not_found,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
