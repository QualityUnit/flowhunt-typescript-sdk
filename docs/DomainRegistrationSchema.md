# DomainRegistrationSchema

RDAP registration details for the reviewed homepage\'s domain.  ``registration_data_available`` False means the registry publishes nothing over RDAP, which is why only ``host`` is filled in and ``error`` is not set. ``not_found`` True means the registry does publish, and has no record of this domain: it is unregistered or misspelled. Both default to the pre-existing reading so reviews stored before the flags existed keep rendering as they do today.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [optional] [default to undefined]
**expires_at** | **string** |  | [optional] [default to undefined]
**days_remaining** | **number** |  | [optional] [default to undefined]
**registrar** | **string** |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]
**registration_data_available** | **boolean** |  | [optional] [default to true]
**not_found** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { DomainRegistrationSchema } from 'flowhunt';

const instance: DomainRegistrationSchema = {
    host,
    expires_at,
    days_remaining,
    registrar,
    error,
    registration_data_available,
    not_found,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
