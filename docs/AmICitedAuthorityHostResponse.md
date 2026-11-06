# AmICitedAuthorityHostResponse

One measured host: it ranked in the window and carries an authority score.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_self** | **boolean** |  | [optional] [default to false]
**is_competitor** | **boolean** |  | [optional] [default to false]
**best_position** | **number** |  | [default to undefined]
**appearances** | **number** |  | [default to undefined]
**average_position** | **number** |  | [default to undefined]
**weighted_position** | **number** |  | [optional] [default to undefined]
**weighted_appearances** | **number** |  | [default to undefined]
**authority_score** | **number** |  | [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**snapshot_date** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAuthorityHostResponse } from 'flowhunt';

const instance: AmICitedAuthorityHostResponse = {
    host,
    is_self,
    is_competitor,
    best_position,
    appearances,
    average_position,
    weighted_position,
    weighted_appearances,
    authority_score,
    backlinks,
    referring_domains,
    snapshot_date,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
