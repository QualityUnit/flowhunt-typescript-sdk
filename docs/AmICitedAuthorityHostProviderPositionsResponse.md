# AmICitedAuthorityHostProviderPositionsResponse

Full-window position totals for one measured host and AI engine.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**provider** | **string** |  | [default to undefined]
**position_sum** | **number** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**observed_date** | **string** |  | [default to undefined]
**is_self** | **boolean** |  | [optional] [default to false]
**is_competitor** | **boolean** |  | [optional] [default to false]
**authority_score** | **number** |  | [default to undefined]
**backlinks** | **number** |  | [optional] [default to undefined]
**referring_domains** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedAuthorityHostProviderPositionsResponse } from 'flowhunt';

const instance: AmICitedAuthorityHostProviderPositionsResponse = {
    host,
    provider,
    position_sum,
    citations,
    observed_date,
    is_self,
    is_competitor,
    authority_score,
    backlinks,
    referring_domains,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
