# LostLinkSchema

A monitored link that is gone or passes nothing, with who to ask.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**backlink_id** | **string** |  | [default to undefined]
**source_url** | **string** |  | [default to undefined]
**destination_url** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**reason** | **string** |  | [default to undefined]
**anchor_text** | **string** |  | [optional] [default to undefined]
**rel_attributes** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**issues** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**lost_at** | **string** |  | [optional] [default to undefined]
**clicks** | **number** |  | [optional] [default to undefined]
**partner_id** | **string** |  | [optional] [default to undefined]
**partner_name** | **string** |  | [optional] [default to undefined]
**partner_email** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LostLinkSchema } from 'flowhunt';

const instance: LostLinkSchema = {
    backlink_id,
    source_url,
    destination_url,
    status,
    reason,
    anchor_text,
    rel_attributes,
    issues,
    lost_at,
    clicks,
    partner_id,
    partner_name,
    partner_email,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
