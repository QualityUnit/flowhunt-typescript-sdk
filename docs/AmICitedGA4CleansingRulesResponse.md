# AmICitedGA4CleansingRulesResponse

A complete rule set plus its current configuration generation metadata.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**generation_id** | **string** |  | [optional] [default to undefined]
**fingerprint** | **string** |  | [optional] [default to undefined]
**published_at** | **string** |  | [optional] [default to undefined]
**event_name_mapping** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**conversion_events** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**internal_traffic** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**test_traffic** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**channel_mapping** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**technical_referrers** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**ai_assistant_hosts** | [**Array&lt;AmICitedGA4CleansingRuleRequestOutput&gt;**](AmICitedGA4CleansingRuleRequestOutput.md) |  | [optional] [default to undefined]
**available_fields** | **{ [key: string]: Array&lt;string&gt;; }** |  | [optional] [default to undefined]
**available_operators** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**max_depth** | **number** |  | [optional] [default to 3]
**max_predicates** | **number** |  | [optional] [default to 50]

## Example

```typescript
import { AmICitedGA4CleansingRulesResponse } from 'flowhunt';

const instance: AmICitedGA4CleansingRulesResponse = {
    generation_id,
    fingerprint,
    published_at,
    event_name_mapping,
    conversion_events,
    internal_traffic,
    test_traffic,
    channel_mapping,
    technical_referrers,
    ai_assistant_hosts,
    available_fields,
    available_operators,
    max_depth,
    max_predicates,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
