# AmICitedPaidKeywordPagePairResponse

One (keyword, page) pair a domain pays for, aggregated over the requested window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**keyword_raw** | **string** |  | [default to undefined]
**keyword_norm** | **string** |  | [default to undefined]
**page** | **string** |  | [default to undefined]
**currency_code** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**average_cpc_micros** | **number** |  | [default to undefined]
**source** | **string** |  | [default to undefined]
**ambiguous** | **boolean** |  | [optional] [default to false]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedPaidKeywordPagePairResponse } from 'flowhunt';

const instance: AmICitedPaidKeywordPagePairResponse = {
    keyword_raw,
    keyword_norm,
    page,
    currency_code,
    impressions,
    clicks,
    cost_micros,
    conversions,
    average_cpc_micros,
    source,
    ambiguous,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
