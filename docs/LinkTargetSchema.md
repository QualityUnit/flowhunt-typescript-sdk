# LinkTargetSchema

One priority page with its link counts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**url** | **string** |  | [default to undefined]
**priority** | [**LinkTargetPriority**](LinkTargetPriority.md) |  | [default to undefined]
**target_links** | **number** |  | [default to undefined]
**max_new_links_per_month** | **number** |  | [default to undefined]
**note** | **string** |  | [optional] [default to undefined]
**live_links** | **number** | Active monitored backlinks to the page | [default to undefined]
**pending_links** | **number** | Agreed links not yet confirmed live | [default to undefined]
**recent_links** | **number** | Live or agreed links dated within the pacing window | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkTargetSchema } from 'flowhunt';

const instance: LinkTargetSchema = {
    target_id,
    domain_id,
    url,
    priority,
    target_links,
    max_new_links_per_month,
    note,
    live_links,
    pending_links,
    recent_links,
    created_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
