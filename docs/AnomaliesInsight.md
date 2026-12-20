# AnomaliesInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**report** | **string** |  | [default to undefined]
**points** | [**Array&lt;AnomalyPoint&gt;**](AnomalyPoint.md) |  | [default to undefined]
**incidents** | [**Array&lt;AnomalyIncident&gt;**](AnomalyIncident.md) |  | [default to undefined]
**revenue_per_click** | **number** |  | [optional] [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**has_orders** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AnomaliesInsight } from 'flowhunt';

const instance: AnomaliesInsight = {
    start_date,
    end_date,
    report,
    points,
    incidents,
    revenue_per_click,
    currency,
    has_orders,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
