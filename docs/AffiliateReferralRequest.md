# AffiliateReferralRequest

The affiliate identifiers a freshly created account came in with.  Both are attacker-controlled (a cookie and a query param off a public link), so they are length-capped here and treated as opaque strings from then on — stored and forwarded to Post Affiliate Pro as JSON, never interpolated.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_user_id** | **string** |  | [optional] [default to undefined]
**pap_visitor_id** | **string** |  | [optional] [default to undefined]
**a_aid** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AffiliateReferralRequest } from 'flowhunt';

const instance: AffiliateReferralRequest = {
    expected_user_id,
    pap_visitor_id,
    a_aid,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
