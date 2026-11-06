# AmICitedStrikingDistanceEngineResponse

One search engine\'s position on one query.  The report\'s most actionable column: a query at 8 on Google and 2 on Bing is a Google-specific problem, which an aggregate across engines would hide.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**platform** | **string** |  | [default to undefined]
**position** | **number** |  | [optional] [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]

## Example

```typescript
import { AmICitedStrikingDistanceEngineResponse } from 'flowhunt';

const instance: AmICitedStrikingDistanceEngineResponse = {
    platform,
    position,
    impressions,
    clicks,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
