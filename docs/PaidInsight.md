# PaidInsight


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**start_date** | **string** |  | [default to undefined]
**end_date** | **string** |  | [default to undefined]
**report** | **string** |  | [default to undefined]
**points** | [**Array&lt;PaidPoint&gt;**](PaidPoint.md) |  | [default to undefined]
**hours** | [**Array&lt;PaidHourItem&gt;**](PaidHourItem.md) |  | [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**restricted** | **boolean** |  | [default to undefined]

## Example

```typescript
import { PaidInsight } from 'flowhunt';

const instance: PaidInsight = {
    start_date,
    end_date,
    report,
    points,
    hours,
    currency,
    restricted,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
