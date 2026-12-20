# CitedProspectSchema

A third-party page the AI assistants cited for the domain\'s prompts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**host** | **string** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**prompts** | **number** |  | [default to undefined]
**providers** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**answers_without_us** | **number** | Answers that cited this page and none of the domain\&#39;s hosts | [default to undefined]
**last_cited_at** | **string** |  | [optional] [default to undefined]
**has_backlink** | **boolean** | A live monitored link from this site | [default to undefined]
**partner** | [**PartnerRefSchema**](PartnerRefSchema.md) |  | [optional] [default to undefined]

## Example

```typescript
import { CitedProspectSchema } from 'flowhunt';

const instance: CitedProspectSchema = {
    url,
    host,
    citations,
    prompts,
    providers,
    answers_without_us,
    last_cited_at,
    has_backlink,
    partner,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
