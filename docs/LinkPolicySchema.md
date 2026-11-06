# LinkPolicySchema

Site-wide density limits, scope filters and apply cadence.  Both the shape the settings endpoint returns and the one it takes, so the defaults here are the defaults a domain that has never set a policy reads back: no scope patterns, which means every page is in scope, and no repeat, which means apply runs only when a person or a webhook asks.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**max_links_per_page** | **number** | How many editorial links one page may carry. Editorial is the same split the site audit\&#39;s link reports offer: anchors in the page\&#39;s main content or body count, and anchors in its navigation, header, sidebar or footer do not. An anchor that goes nowhere is not counted either: a same-page \&#39;#\&#39; jump, an empty href, or a javascript: URL. | [optional] [default to 40]
**max_per_keyword** | **number** |  | [optional] [default to 2]
**max_per_destination** | **number** |  | [optional] [default to 5]
**max_per_paragraph** | **number** |  | [optional] [default to 2]
**min_paragraph_length** | **number** |  | [optional] [default to 30]
**min_chars_between_links** | **number** |  | [optional] [default to 20]
**include_url_patterns** | **Array&lt;string&gt;** | Regular expressions; when given, links are only written on pages whose URL matches one of them. | [optional] [default to undefined]
**exclude_url_patterns** | **Array&lt;string&gt;** | Regular expressions; a page whose URL matches any of them is never written to, even if an include pattern matched it. | [optional] [default to undefined]
**repeat_every_days** | **number** |  | [optional] [default to undefined]
**keyword_match** | [**LinkKeywordMatch**](LinkKeywordMatch.md) | What counts as a rule\&#39;s keyword on a page. \&#39;exact\&#39; links the keyword\&#39;s own words and nothing else. \&#39;word_forms\&#39; also links the same words in another form, so a rule for \&#39;customer service\&#39; reaches \&#39;customer services\&#39; and \&quot;Customer Service\&#39;s\&quot; as well, and still not a different phrase such as \&#39;support desk\&#39;. | [optional] [default to undefined]
**max_anchor_extra_words** | **number** | How many words of the surrounding sentence a suggested anchor may take beyond the keyword itself, so a site\&#39;s links read as its own phrasing instead of the same keyword repeated. 0, the default, links the keyword and nothing else; 1 on \&#39;the best help desk software\&#39; gives \&#39;help desk software\&#39; and 2 gives \&#39;best help desk software\&#39;. The reach stops at any punctuation and at any function word, which keeps the anchor inside one noun phrase. | [optional] [default to 0]
**relevance** | [**LinkRelevance**](LinkRelevance.md) | How much of a page has to be about the keyword before it is linked, scored with BM25 from how often the keyword occurs in how many words. \&#39;off\&#39; suggests every match. \&#39;lenient\&#39;, \&#39;balanced\&#39; and \&#39;strict\&#39; drop the pages that only mention the keyword in passing, in that order: on a 1,500-word page they ask for roughly two, four and fourteen mentions. | [optional] [default to undefined]

## Example

```typescript
import { LinkPolicySchema } from 'flowhunt';

const instance: LinkPolicySchema = {
    max_links_per_page,
    max_per_keyword,
    max_per_destination,
    max_per_paragraph,
    min_paragraph_length,
    min_chars_between_links,
    include_url_patterns,
    exclude_url_patterns,
    repeat_every_days,
    keyword_match,
    max_anchor_extra_words,
    relevance,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
