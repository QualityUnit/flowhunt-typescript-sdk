# CompetitorVelocitySectionSchema

Windowed sitemap publishing activity for one host section.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**path** | **string** |  | [default to undefined]
**depth** | **number** |  | [default to undefined]
**added** | **number** |  | [default to undefined]
**removed** | **number** |  | [default to undefined]
**edited** | **number** |  | [optional] [default to undefined]
**changed_total** | **number** |  | [default to undefined]
**url_count** | **number** |  | [optional] [default to undefined]
**change_rate** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { CompetitorVelocitySectionSchema } from 'flowhunt';

const instance: CompetitorVelocitySectionSchema = {
    host,
    is_own_domain,
    path,
    depth,
    added,
    removed,
    edited,
    changed_total,
    url_count,
    change_rate,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
