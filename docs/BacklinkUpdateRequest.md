# BacklinkUpdateRequest

Payload for changing a backlink\'s mutable settings.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**note** | **string** |  | [optional] [default to undefined]
**check_interval_seconds** | **number** |  | [optional] [default to undefined]
**link_created_at** | **string** |  | [optional] [default to undefined]
**render_with_browser** | **boolean** |  | [optional] [default to undefined]
**partner_id** | **string** |  | [optional] [default to undefined]
**owner_user_id** | **string** |  | [optional] [default to undefined]
**cost_amount** | **number** |  | [optional] [default to undefined]
**cost_currency** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkUpdateRequest } from 'flowhunt';

const instance: BacklinkUpdateRequest = {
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
