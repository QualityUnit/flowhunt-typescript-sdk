# LighthouseReportRequest

One URL or a representative sample from one completed audit run.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**strategy** | **string** |  | [optional] [default to StrategyEnum_Mobile]
**url** | **string** |  | [optional] [default to undefined]
**run_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { LighthouseReportRequest } from 'flowhunt';

const instance: LighthouseReportRequest = {
    strategy,
    url,
    run_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
