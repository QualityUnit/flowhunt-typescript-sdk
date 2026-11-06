# AmICitedDirectoryNodeResponse

One directory, carrying the totals of every URL beneath it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**directory** | **string** |  | [default to undefined]
**url_count** | **number** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**ctr** | **number** |  | [default to undefined]
**average_position** | **number** |  | [default to undefined]
**paid_clicks** | **number** |  | [default to undefined]
**paid_impressions** | **number** |  | [default to undefined]
**paid_conversions** | **number** |  | [default to undefined]
**paid_spend** | [**Array&lt;AmICitedDirectoryMoneyResponse&gt;**](AmICitedDirectoryMoneyResponse.md) |  | [optional] [default to undefined]
**has_children** | **boolean** |  | [default to undefined]
**previous_clicks** | **number** |  | [optional] [default to undefined]
**previous_impressions** | **number** |  | [optional] [default to undefined]
**previous_paid_clicks** | **number** |  | [optional] [default to undefined]
**previous_paid_impressions** | **number** |  | [optional] [default to undefined]
**previous_paid_spend** | [**Array&lt;AmICitedDirectoryMoneyResponse&gt;**](AmICitedDirectoryMoneyResponse.md) |  | [optional] [default to undefined]
**previous_url_count** | **number** |  | [optional] [default to undefined]
**previous_average_position** | **number** |  | [optional] [default to undefined]
**clicks_change** | **number** |  | [optional] [default to undefined]
**visits** | **number** |  | [optional] [default to undefined]
**attributed_conversions** | **number** |  | [optional] [default to undefined]
**revenue** | [**Array&lt;AmICitedDirectoryMoneyResponse&gt;**](AmICitedDirectoryMoneyResponse.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedDirectoryNodeResponse } from 'flowhunt';

const instance: AmICitedDirectoryNodeResponse = {
    directory,
    url_count,
    impressions,
    clicks,
    ctr,
    average_position,
    paid_clicks,
    paid_impressions,
    paid_conversions,
    paid_spend,
    has_children,
    previous_clicks,
    previous_impressions,
    previous_paid_clicks,
    previous_paid_impressions,
    previous_paid_spend,
    previous_url_count,
    previous_average_position,
    clicks_change,
    visits,
    attributed_conversions,
    revenue,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
