# ClaritySegmentResponse

A Clarity channel, a device type or an AI assistant that sent visitors.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**sessions** | **number** |  | [default to undefined]
**friction_rate** | **number** |  | [default to undefined]
**frustrated_sessions** | **number** |  | [default to undefined]
**scroll_depth** | **number** |  | [default to undefined]
**active_seconds** | **number** |  | [default to undefined]
**engagement_seconds** | **number** |  | [default to undefined]
**pages_per_session** | **number** |  | [default to undefined]
**name** | **string** | Clarity channel (e.g. AIPlatform), device (PC, Mobile, Tablet) or source host | [default to undefined]
**share** | **number** |  | [default to undefined]
**previous_sessions** | **number** |  | [default to undefined]
**is_ai** | **boolean** |  | [default to undefined]

## Example

```typescript
import { ClaritySegmentResponse } from 'flowhunt';

const instance: ClaritySegmentResponse = {
    sessions,
    friction_rate,
    frustrated_sessions,
    scroll_depth,
    active_seconds,
    engagement_seconds,
    pages_per_session,
    name,
    share,
    previous_sessions,
    is_ai,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
