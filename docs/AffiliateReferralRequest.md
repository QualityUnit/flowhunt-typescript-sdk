# AffiliateReferralRequest

The affiliate identifiers a freshly created account came in with.  Both are attacker-controlled (a cookie and a query param off a public link), so they are length-capped here and treated as opaque strings from then on — stored and forwarded to Post Affiliate Pro as JSON, never interpolated. Control characters are refused too: no real PAP id carries one, and Postgres rejects a NUL byte in a text column, which would surface as a 500 the browser retries on every app load.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**expected_user_id** | **string** |  | [optional] [default to undefined]
**pap_visitor_id** | **string** |  | [optional] [default to undefined]
**a_aid** | **string** |  | [optional] [default to undefined]
**app** | **string** |  | [optional] [default to undefined]
**utm_source** | **string** |  | [optional] [default to undefined]
**utm_medium** | **string** |  | [optional] [default to undefined]
**utm_campaign** | **string** |  | [optional] [default to undefined]
**utm_term** | **string** |  | [optional] [default to undefined]
**utm_content** | **string** |  | [optional] [default to undefined]
**gclid** | **string** |  | [optional] [default to undefined]
**gbraid** | **string** |  | [optional] [default to undefined]
**wbraid** | **string** |  | [optional] [default to undefined]
**msclkid** | **string** |  | [optional] [default to undefined]
**fbc** | **string** |  | [optional] [default to undefined]
**fbp** | **string** |  | [optional] [default to undefined]
**li_fat_id** | **string** |  | [optional] [default to undefined]
**ttclid** | **string** |  | [optional] [default to undefined]
**ga_client_id** | **string** |  | [optional] [default to undefined]
**ga_session_id** | **string** |  | [optional] [default to undefined]
**ga_session_number** | **string** |  | [optional] [default to undefined]
**referrer_host** | **string** |  | [optional] [default to undefined]
**landing_path** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AffiliateReferralRequest } from 'flowhunt';

const instance: AffiliateReferralRequest = {
    expected_user_id,
    pap_visitor_id,
    a_aid,
    app,
    utm_source,
    utm_medium,
    utm_campaign,
    utm_term,
    utm_content,
    gclid,
    gbraid,
    wbraid,
    msclkid,
    fbc,
    fbp,
    li_fat_id,
    ttclid,
    ga_client_id,
    ga_session_id,
    ga_session_number,
    referrer_host,
    landing_path,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
