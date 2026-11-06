# AmICitedEshopCustomerIdentityRequest

Whether this shop\'s customers may be stored as themselves.  Its own request, and deliberately carrying nothing else: the decision is made while the shop is being connected, before a reporting currency has been chosen, so a schema that also demanded one would refuse it at exactly the moment it is taken.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**store_customer_identity** | **boolean** | False -- the default every domain keeps -- is the importer\&#39;s standing behaviour: an HMAC of the email and no personal data at all. True is an explicit decision to accept personal data. | [default to undefined]

## Example

```typescript
import { AmICitedEshopCustomerIdentityRequest } from 'flowhunt';

const instance: AmICitedEshopCustomerIdentityRequest = {
    store_customer_identity,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
