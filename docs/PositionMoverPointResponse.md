# PositionMoverPointResponse

One entity with measurements across both selected periods.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**entity** | **string** |  | [default to undefined]
**group** | [**PositionMoverGroup**](PositionMoverGroup.md) |  | [default to undefined]
**previous_position** | **number** |  | [default to undefined]
**current_position** | **number** |  | [default to undefined]
**previous_clicks** | **number** |  | [default to undefined]
**current_clicks** | **number** |  | [default to undefined]
**previous_impressions** | **number** |  | [default to undefined]
**current_impressions** | **number** |  | [default to undefined]
**reason** | [**MoveReason**](MoveReason.md) |  | [default to undefined]
**previous_paid_clicks** | **number** |  | [optional] [default to undefined]
**current_paid_clicks** | **number** |  | [optional] [default to undefined]
**current_gsc_reported** | **boolean** |  | [default to undefined]
**url_depth** | **number** |  | [optional] [default to undefined]
**page_type** | **string** |  | [optional] [default to undefined]
**content_format** | **string** |  | [optional] [default to undefined]
**content_angle** | **string** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { PositionMoverPointResponse } from 'flowhunt';

const instance: PositionMoverPointResponse = {
    entity,
    group,
    previous_position,
    current_position,
    previous_clicks,
    current_clicks,
    previous_impressions,
    current_impressions,
    reason,
    previous_paid_clicks,
    current_paid_clicks,
    current_gsc_reported,
    url_depth,
    page_type,
    content_format,
    content_angle,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
