# BacklinkCreateRequest

Payload for registering one backlink to monitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**source_url** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**check_interval_seconds** | **number** |  | [optional] [default to undefined]
**link_created_at** | **string** |  | [optional] [default to undefined]
**render_with_browser** | **boolean** | Fetch the source page in a real browser so links added by JavaScript are seen. Costs more credits per check. | [optional] [default to false]
**partner_id** | **string** |  | [optional] [default to undefined]
**owner_user_id** | **string** |  | [optional] [default to undefined]
**cost_amount** | **number** |  | [optional] [default to undefined]
**cost_currency** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkCreateRequest } from 'flowhunt';

const instance: BacklinkCreateRequest = {
    source_url,
    destination_url,
    note,
    check_interval_seconds,
    link_created_at,
    render_with_browser,
    partner_id,
    owner_user_id,
    cost_amount,
    cost_currency,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
