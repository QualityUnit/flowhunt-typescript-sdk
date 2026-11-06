# SemanticScatterDomainScore

Read-time weighted position score for one host on a prompt\'s scatter.  Computed per request from the citations for the prompt\'s plotted hosts over the selected day range (see ``app.application.amicited.semantic_map.scoring``) — never persisted into the map blob, so a stale map still shows fresh rankings. The whole ``domains`` array is optional on the wire, so older cached payloads and the domain-wide map render unchanged when it is absent.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**score** | **number** |  | [default to undefined]
**citation_score** | **number** |  | [default to undefined]
**mention_score** | **number** |  | [optional] [default to undefined]
**score_version** | **string** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**cited_runs** | **number** |  | [default to undefined]
**total_runs** | **number** |  | [default to undefined]
**best_position** | **number** |  | [optional] [default to undefined]
**median_position** | **number** |  | [optional] [default to undefined]
**position_inferred** | **boolean** |  | [optional] [default to false]
**last_cited_at** | **string** |  | [optional] [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**you** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { SemanticScatterDomainScore } from 'flowhunt';

const instance: SemanticScatterDomainScore = {
    host,
    score,
    citation_score,
    mention_score,
    score_version,
    citations,
    cited_runs,
    total_runs,
    best_position,
    median_position,
    position_inferred,
    last_cited_at,
    providers,
    you,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
