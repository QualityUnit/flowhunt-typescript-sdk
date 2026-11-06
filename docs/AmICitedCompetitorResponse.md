# AmICitedCompetitorResponse

Response payload representing a single AmICited competitor.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**competitor_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**competitor_name** | **string** |  | [default to undefined]
**competitor_domain** | **string** |  | [optional] [default to undefined]
**competitor_domain_id** | **string** |  | [optional] [default to undefined]
**is_active** | **boolean** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**web_vitals** | [**AmICitedSourceWebVitals**](AmICitedSourceWebVitals.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedCompetitorResponse } from 'flowhunt';

const instance: AmICitedCompetitorResponse = {
    competitor_id,
    workspace_id,
    domain_id,
    competitor_name,
    competitor_domain,
    competitor_domain_id,
    is_active,
    created_at,
    updated_at,
    web_vitals,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
