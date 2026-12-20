# LocalResultItem

One AI answer Desktop checked in the user\'s browser.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**prompt_id** | **string** |  | [optional] [default to undefined]
**prompt** | **string** | Prompt text. | [default to undefined]
**engine** | [**LocalResultEngine**](LocalResultEngine.md) | Engine that answered. | [default to undefined]
**country** | **string** | ISO alpha-2 country the check ran from. | [default to undefined]
**checked_at** | **string** | When the check ran; a naive value is read as UTC. | [default to undefined]
**status** | [**LocalResultStatus**](LocalResultStatus.md) | How the check ended. | [default to undefined]
**reason** | **string** |  | [optional] [default to undefined]
**answer** | **string** |  | [optional] [default to undefined]
**sources** | [**Array&lt;LocalResultSource&gt;**](LocalResultSource.md) | Links the answer cited. | [optional] [default to undefined]
**fan_out_queries** | **Array&lt;string&gt;** | Search queries observed for this engine\&#39;s answer. | [optional] [default to undefined]
**organic_results** | [**Array&lt;LocalResultSource&gt;**](LocalResultSource.md) |  | [optional] [default to undefined]
**brand** | [**LocalResultBrandMention**](LocalResultBrandMention.md) |  | [optional] [default to undefined]
**domain** | [**LocalResultDomainMention**](LocalResultDomainMention.md) |  | [optional] [default to undefined]
**competitors** | [**Array&lt;LocalResultCompetitorMention&gt;**](LocalResultCompetitorMention.md) | Competitors the answer names. | [optional] [default to undefined]

## Example

```typescript
import { LocalResultItem } from 'flowhunt';

const instance: LocalResultItem = {
    prompt_id,
    prompt,
    engine,
    country,
    checked_at,
    status,
    reason,
    answer,
    sources,
    fan_out_queries,
    organic_results,
    brand,
    domain,
    competitors,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
