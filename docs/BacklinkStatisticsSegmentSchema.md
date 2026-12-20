# BacklinkStatisticsSegmentSchema

One row of a breakdown of the links added in the window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**key** | **string** |  | [default to undefined]
**label** | **string** |  | [optional] [default to undefined]
**added** | **number** |  | [default to undefined]
**active** | **number** |  | [default to undefined]
**average_domain_rank** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { BacklinkStatisticsSegmentSchema } from 'flowhunt';

const instance: BacklinkStatisticsSegmentSchema = {
    key,
    label,
    added,
    active,
    average_domain_rank,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
