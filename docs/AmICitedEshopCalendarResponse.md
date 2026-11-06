# AmICitedEshopCalendarResponse

Calendar patterns for one domain and window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**weekdays** | [**Array&lt;AmICitedEshopCalendarSlot&gt;**](AmICitedEshopCalendarSlot.md) |  | [default to undefined]
**day_types** | [**Array&lt;AmICitedEshopCalendarSlot&gt;**](AmICitedEshopCalendarSlot.md) | Slot 0 is weekdays, 1 weekend days and 2 public holidays. Each day counts once, a holiday is taken out of the weekday or weekend it fell on, and slot 2 is absent when no holiday fell in the window. | [default to undefined]
**holidays** | [**Array&lt;AmICitedEshopCalendarHoliday&gt;**](AmICitedEshopCalendarHoliday.md) |  | [default to undefined]
**holidays_status** | **string** | not_configured: no market saved in Important events, so no day is a holiday. unavailable: the holiday feed could not be read, so holidays count as ordinary days. | [default to undefined]
**days_of_month** | [**Array&lt;AmICitedEshopCalendarSlot&gt;**](AmICitedEshopCalendarSlot.md) |  | [default to undefined]
**months** | [**Array&lt;AmICitedEshopCalendarSlot&gt;**](AmICitedEshopCalendarSlot.md) |  | [default to undefined]
**hours** | [**Array&lt;AmICitedEshopCalendarSlot&gt;**](AmICitedEshopCalendarSlot.md) |  | [default to undefined]
**heatmap** | [**Array&lt;AmICitedEshopHeatmapCell&gt;**](AmICitedEshopHeatmapCell.md) |  | [default to undefined]
**week_of_month** | [**Array&lt;AmICitedEshopTradingDaySlot&gt;**](AmICitedEshopTradingDaySlot.md) |  | [default to undefined]
**payday_window** | [**Array&lt;AmICitedEshopTradingDaySlot&gt;**](AmICitedEshopTradingDaySlot.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**min_occurrences_for_average** | **number** | Below this a slot is one observation, not an average. | [default to undefined]

## Example

```typescript
import { AmICitedEshopCalendarResponse } from 'flowhunt';

const instance: AmICitedEshopCalendarResponse = {
    weekdays,
    day_types,
    holidays,
    holidays_status,
    days_of_month,
    months,
    hours,
    heatmap,
    week_of_month,
    payday_window,
    currency_code,
    min_occurrences_for_average,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
