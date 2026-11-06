# LinkedInMoversRowResponse

Compare one campaign group\'s current and previous delivery.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**current** | [**LinkedInMoversMetricsResponse**](LinkedInMoversMetricsResponse.md) |  | [default to undefined]
**previous** | [**LinkedInMoversMetricsResponse**](LinkedInMoversMetricsResponse.md) |  | [default to undefined]
**changes** | [**{ [key: string]: LinkedInMetricChangeResponse; }**](LinkedInMetricChangeResponse.md) |  | [default to undefined]
**status** | **string** |  | [default to undefined]

## Example

```typescript
import { LinkedInMoversRowResponse } from 'flowhunt';

const instance: LinkedInMoversRowResponse = {
    campaign_id,
    campaign_name,
    current,
    previous,
    changes,
    status,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
