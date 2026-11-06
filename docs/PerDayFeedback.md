# PerDayFeedback

Per-day feedback event breakdown for the sessions chart.  Each signal segment sums the day\'s deduplicated per-message counts into an event total — a message toggled down→up→down contributes once, in its final state — so several signals on one session each add to their own segment. ``session_count`` is the day\'s session total and is rendered as its own chart segment. ``escalated`` counts sessions rather than events — a session that reached a human is one escalation however many assist steps ran.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**date** | **string** | Date in YYYY-MM-DD format | [default to undefined]
**positive** | **number** | Count of positive feedback events | [optional] [default to 0]
**negative** | **number** | Count of negative feedback events | [optional] [default to 0]
**error** | **number** | Count of error messages | [optional] [default to 0]
**session_count** | **number** | Total sessions created that day | [optional] [default to 0]
**escalated** | **number** | Count of sessions escalated to a human | [optional] [default to 0]

## Example

```typescript
import { PerDayFeedback } from 'flowhunt';

const instance: PerDayFeedback = {
    date,
    positive,
    negative,
    error,
    session_count,
    escalated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
