# LinkTargetCandidateSchema

A page that could become a priority page, with its traffic.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**clicks** | **number** | Organic search clicks | [default to undefined]
**impressions** | **number** | Organic search impressions | [default to undefined]
**average_position** | **number** |  | [optional] [default to undefined]
**paid_clicks** | **number** | Clicks from paid search ads | [optional] [default to 0]
**paid_cost_micros** | **number** |  | [optional] [default to undefined]
**paid_currency** | **string** |  | [optional] [default to undefined]
**visits** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { LinkTargetCandidateSchema } from 'flowhunt';

const instance: LinkTargetCandidateSchema = {
    url,
    clicks,
    impressions,
    average_position,
    paid_clicks,
    paid_cost_micros,
    paid_currency,
    visits,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
