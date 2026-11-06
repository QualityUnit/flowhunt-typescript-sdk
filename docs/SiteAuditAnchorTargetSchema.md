# SiteAuditAnchorTargetSchema

One destination and how varied the anchors pointing at it are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**links** | **number** |  | [default to undefined]
**distinct_anchors** | **number** |  | [default to undefined]
**diversity** | **number** |  | [optional] [default to undefined]
**top_anchor** | **string** |  | [optional] [default to undefined]
**top_anchor_share** | **number** |  | [optional] [default to undefined]
**title** | **string** |  | [optional] [default to undefined]
**h1** | **string** |  | [optional] [default to undefined]
**drift** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { SiteAuditAnchorTargetSchema } from 'flowhunt';

const instance: SiteAuditAnchorTargetSchema = {
    url,
    links,
    distinct_anchors,
    diversity,
    top_anchor,
    top_anchor_share,
    title,
    h1,
    drift,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
