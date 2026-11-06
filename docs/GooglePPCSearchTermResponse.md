# GooglePPCSearchTermResponse

One grouped paid search term.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**search_term_norm** | **string** |  | [default to undefined]
**search_term_raw** | **string** |  | [default to undefined]
**matched_keyword_norm** | **string** |  | [default to undefined]
**campaign_id** | **string** |  | [default to undefined]
**campaign_name** | **string** |  | [default to undefined]
**ad_group_id** | **string** |  | [default to undefined]
**ad_group_name** | **string** |  | [default to undefined]
**impressions** | **number** |  | [default to undefined]
**clicks** | **number** |  | [default to undefined]
**cost_micros** | **number** |  | [default to undefined]
**conversions** | **number** |  | [default to undefined]
**currency_code** | **string** |  | [optional] [default to undefined]
**intent** | **string** |  | [optional] [default to undefined]
**intent_confidence** | **number** |  | [optional] [default to undefined]

## Example

```typescript
import { GooglePPCSearchTermResponse } from 'flowhunt';

const instance: GooglePPCSearchTermResponse = {
    search_term_norm,
    search_term_raw,
    matched_keyword_norm,
    campaign_id,
    campaign_name,
    ad_group_id,
    ad_group_name,
    impressions,
    clicks,
    cost_micros,
    conversions,
    currency_code,
    intent,
    intent_confidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
