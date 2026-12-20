# AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema

One priority page ranked for an offered link, with why.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | [**LinkTargetSchema**](LinkTargetSchema.md) |  | [default to undefined]
**score** | **number** |  | [default to undefined]
**intent** | **number** |  | [optional] [default to undefined]
**need** | **number** | Share of the target still missing, 0 to 1 | [default to undefined]
**pacing** | **number** | 1 when the page has room this month | [default to undefined]
**priority_weight** | **number** |  | [default to undefined]
**target_reached** | **boolean** |  | [default to undefined]
**pace_limited** | **boolean** |  | [default to undefined]
**source_host_already_links** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema } from 'flowhunt';

const instance: AppPresentationSchemasResponsesAmicitedLinkExchangeLinkSuggestionSchema = {
    target,
    score,
    intent,
    need,
    pacing,
    priority_weight,
    target_reached,
    pace_limited,
    source_host_already_links,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
