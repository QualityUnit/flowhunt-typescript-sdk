# AmICitedOrganicLiftDay

One day\'s spend and weighted branded/non-branded organic measurements.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** |  | [default to undefined]
**ad_spend_micros** | **number** |  | [default to undefined]
**channels** | [**Array&lt;AmICitedOrganicLiftChannelDay&gt;**](AmICitedOrganicLiftChannelDay.md) | Per-platform split of ad_spend_micros with that day\&#39;s paid clicks. | [default to undefined]
**branded_clicks** | **number** |  | [default to undefined]
**branded_impressions** | **number** |  | [default to undefined]
**branded_average_position** | **number** |  | [default to undefined]
**non_branded_clicks** | **number** |  | [default to undefined]
**non_branded_impressions** | **number** |  | [default to undefined]
**non_branded_average_position** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedOrganicLiftDay } from 'flowhunt';

const instance: AmICitedOrganicLiftDay = {
    date,
    ad_spend_micros,
    channels,
    branded_clicks,
    branded_impressions,
    branded_average_position,
    non_branded_clicks,
    non_branded_impressions,
    non_branded_average_position,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
