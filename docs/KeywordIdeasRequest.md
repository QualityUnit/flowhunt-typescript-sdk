# KeywordIdeasRequest

Seeds and filters for one page of keyword ideas.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**workspace_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**country** | **string** | ISO 3166-1 alpha-2 country code. | [default to undefined]
**language** | **string** | ISO 639-1 language code. | [default to undefined]
**network** | [**PlannerNetwork**](PlannerNetwork.md) |  | [optional] [default to undefined]
**refresh** | **boolean** | Bypass the cached answer and ask Google again. | [optional] [default to false]
**keywords** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**url** | **string** |  | [optional] [default to undefined]
**page_token** | **string** |  | [optional] [default to undefined]
**exclude_terms** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**exclude_noise** | **boolean** | Drop job, login and support-number interpretations. | [optional] [default to true]
**intents** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**sort** | [**IdeaSort**](IdeaSort.md) |  | [optional] [default to undefined]

## Example

```typescript
import { KeywordIdeasRequest } from 'flowhunt';

const instance: KeywordIdeasRequest = {
    workspace_id,
    domain_id,
    country,
    language,
    network,
    refresh,
    keywords,
    url,
    page_token,
    exclude_terms,
    exclude_noise,
    intents,
    sort,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
