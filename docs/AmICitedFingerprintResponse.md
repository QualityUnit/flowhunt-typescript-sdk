# AmICitedFingerprintResponse

Response schema for a single fingerprint record.  The raw ``fingerprint`` blob (Cloudflare clearance cookies / headers used to evade bot detection) is deliberately NOT exposed to clients — only health and identity metadata are returned. Surfacing the blob would let any caller replay another session\'s bot-evasion credentials.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**fingerprint_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**provider** | **string** |  | [default to undefined]
**user_agent** | **string** |  | [optional] [default to undefined]
**accept_language** | **string** |  | [optional] [default to undefined]
**is_active** | **boolean** |  | [default to undefined]
**success_count** | **number** |  | [default to undefined]
**failure_count** | **number** |  | [default to undefined]
**last_used_at** | **string** |  | [optional] [default to undefined]
**last_success_at** | **string** |  | [optional] [default to undefined]
**last_failure_at** | **string** |  | [optional] [default to undefined]
**last_challenge_at** | **string** |  | [optional] [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**total_uses** | **number** |  | [default to undefined]
**success_rate** | **number** |  | [default to undefined]
**health_score** | **number** |  | [default to undefined]
**needs_refresh** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedFingerprintResponse } from 'flowhunt';

const instance: AmICitedFingerprintResponse = {
    fingerprint_id,
    workspace_id,
    provider,
    user_agent,
    accept_language,
    is_active,
    success_count,
    failure_count,
    last_used_at,
    last_success_at,
    last_failure_at,
    last_challenge_at,
    created_at,
    updated_at,
    total_uses,
    success_rate,
    health_score,
    needs_refresh,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
