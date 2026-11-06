# AmICitedEshopCrossSourceResponse

HTTP response containing all four cross-source reports.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_pnl** | [**Array&lt;AmICitedChannelPerformance&gt;**](AmICitedChannelPerformance.md) |  | [default to undefined]
**blended_acquisition** | [**AmICitedBlendedAcquisition**](AmICitedBlendedAcquisition.md) |  | [default to undefined]
**paid_organic_lift** | [**AmICitedPaidOrganicLift**](AmICitedPaidOrganicLift.md) |  | [default to undefined]
**hourly_alignment** | [**Array&lt;AmICitedHourlyAlignment&gt;**](AmICitedHourlyAlignment.md) |  | [default to undefined]
**largest_hourly_divergences** | **Array&lt;number&gt;** |  | [default to undefined]
**day_of_month_alignment** | [**Array&lt;AmICitedPeriodAlignment&gt;**](AmICitedPeriodAlignment.md) |  | [default to undefined]
**monthly_alignment** | [**Array&lt;AmICitedPeriodAlignment&gt;**](AmICitedPeriodAlignment.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopCrossSourceResponse } from 'flowhunt';

const instance: AmICitedEshopCrossSourceResponse = {
    channel_pnl,
    blended_acquisition,
    paid_organic_lift,
    hourly_alignment,
    largest_hourly_divergences,
    day_of_month_alignment,
    monthly_alignment,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
