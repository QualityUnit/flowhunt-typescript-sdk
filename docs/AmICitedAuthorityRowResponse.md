# AmICitedAuthorityRowResponse

One target\'s authority as the store last had it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**scope** | [**AuthorityScope**](AuthorityScope.md) |  | [default to undefined]
**target** | **string** |  | [default to undefined]
**is_self** | **boolean** |  | [default to undefined]
**competitor_id** | **string** |  | [optional] [default to undefined]
**competitor_name** | **string** |  | [optional] [default to undefined]
**snapshot_date** | **string** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**authority_score** | **number** |  | [optional] [default to undefined]
**new_referring_domains** | **number** |  | [optional] [default to undefined]
**lost_referring_domains** | **number** |  | [optional] [default to undefined]
**previous_authority_score** | **number** |  | [optional] [default to undefined]
**authority_score_change** | **number** |  | [optional] [default to undefined]
**carried_forward** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedAuthorityRowResponse } from 'flowhunt';

const instance: AmICitedAuthorityRowResponse = {
    scope,
    target,
    is_self,
    competitor_id,
    competitor_name,
    snapshot_date,
    referring_domains,
    backlinks,
    authority_score,
    new_referring_domains,
    lost_referring_domains,
    previous_authority_score,
    authority_score_change,
    carried_forward,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
