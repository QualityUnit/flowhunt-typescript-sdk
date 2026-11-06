# RankingsWeekResponse

The published week a response\'s numbers come from.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**week_start** | **string** |  | [default to undefined]
**label** | **string** | ISO week, as in the dated API URLs: 2026-W42. | [default to undefined]
**data_to** | **string** | The last day the numbers cover. | [default to undefined]
**published_at** | **string** |  | [default to undefined]

## Example

```typescript
import { RankingsWeekResponse } from 'flowhunt';

const instance: RankingsWeekResponse = {
    week_start,
    label,
    data_to,
    published_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
