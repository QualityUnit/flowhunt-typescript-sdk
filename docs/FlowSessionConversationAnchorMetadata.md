# FlowSessionConversationAnchorMetadata

Metadata for conversation anchor events.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**can_go_back** | **boolean** | Whether the visitor can go back to the previous anchor | [default to undefined]
**back_keywords** | **Array&lt;string&gt;** | The current anchor\&#39;s Back Keywords, empty when it does not allow Back. The chat disables buttons that send one of them while &#x60;&#x60;can_go_back&#x60;&#x60; is false | [optional] [default to undefined]
**went_back** | **boolean** | True when a step back emitted the event. The chat ends the turn here unless &#x60;&#x60;asks_again&#x60;&#x60; is set | [optional] [default to false]
**asks_again** | **boolean** | True when a run follows the step back to ask the previous anchor\&#39;s question again, so the chat keeps waiting for it | [optional] [default to false]
**replay_message_ids** | **Array&lt;string&gt;** | On a step back that does not ask again, the &#x60;&#x60;message_id&#x60;&#x60; of each message the bot sent right after the previous anchor, in order. The chat shows those messages again; no copies are sent | [optional] [default to undefined]

## Example

```typescript
import { FlowSessionConversationAnchorMetadata } from 'flowhunt';

const instance: FlowSessionConversationAnchorMetadata = {
    can_go_back,
    back_keywords,
    went_back,
    asks_again,
    replay_message_ids,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
