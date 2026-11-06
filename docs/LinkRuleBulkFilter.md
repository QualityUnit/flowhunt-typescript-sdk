# LinkRuleBulkFilter

Every rule a mass action targets when no explicit ids are given.  Carries the same stacked `filter` conditions `GET /rules` accepts (`LINK_RULE_FILTER_FIELDS`), so a mass action by filter can never disagree with the rules table about what \"filtered\" meant.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**filter** | **Array&lt;string&gt;** | Up to 20 &#x60;field:operator:value&#x60; conditions, e.g. &#x60;page:contains:/blog/&#x60;. Different fields AND, and so do repeats of one field, except &#x60;is&#x60;, which ORs: repeat &#x60;page:is:&lt;url&gt;&#x60; to read a list of URLs. A field\&#39;s repeated &#x60;is&#x60; values count as one condition, up to 500 values in all. &#x60;gte&#x60;/&#x60;lte&#x60; take a number, or a YYYY-MM-DD date on a date field. Fields on this report: destination_url (contains, is, is_not, not_contains); keyword (contains, is, is_not, not_contains); locale (is, is_not); priority (gte, lte); status (is, is_not); tag (is, is_not); updated_at (gte, lte). | [optional] [default to undefined]

## Example

```typescript
import { LinkRuleBulkFilter } from 'flowhunt';

const instance: LinkRuleBulkFilter = {
    filter,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
