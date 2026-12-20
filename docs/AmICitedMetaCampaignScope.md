# AmICitedMetaCampaignScope

Which of the mapped accounts\' campaigns the domain imports.  A campaign is the domain\'s by the first match of: listed in ``include_campaign_ids``; listed in ``exclude_campaign_ids`` (then not); its name matching ``name_pattern`` (a case-insensitive regular expression); its ads linking to the domain\'s website when ``match_landing_domain``.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name_pattern** | **string** |  | [optional] [default to undefined]
**match_landing_domain** | **boolean** |  | [optional] [default to false]
**include_campaign_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**exclude_campaign_ids** | **Array&lt;string&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedMetaCampaignScope } from 'flowhunt';

const instance: AmICitedMetaCampaignScope = {
    name_pattern,
    match_landing_domain,
    include_campaign_ids,
    exclude_campaign_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
