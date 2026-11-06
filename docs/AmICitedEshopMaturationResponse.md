# AmICitedEshopMaturationResponse

How long each trading day took to pay for itself.  An attribution lens rather than extra money: a repeat order is already booked inside the calendar day it arrived on, so these totals and the ledger\'s must never be added together.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**days** | [**Array&lt;AmICitedEshopMaturedDay&gt;**](AmICitedEshopMaturedDay.md) |  | [default to undefined]
**curve** | [**Array&lt;AmICitedEshopPaybackPoint&gt;**](AmICitedEshopPaybackPoint.md) |  | [default to undefined]
**summary** | [**AmICitedEshopMaturationSummary**](AmICitedEshopMaturationSummary.md) |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedEshopMaturationResponse } from 'flowhunt';

const instance: AmICitedEshopMaturationResponse = {
    days,
    curve,
    summary,
    currency_code,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
