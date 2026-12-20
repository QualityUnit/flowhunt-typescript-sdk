# ClarityPageResponse

One page, its visitors by source and device, its issues and priority.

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
**url** | **string** |  | [default to undefined]
**previous_sessions** | **number** |  | [default to undefined]
**previous_friction_rate** | **number** |  | [default to undefined]
**organic_sessions** | **number** |  | [default to undefined]
**ai_sessions** | **number** |  | [default to undefined]
**ai_active_seconds** | **number** |  | [default to undefined]
**other_active_seconds** | **number** |  | [default to undefined]
**mobile_sessions** | **number** |  | [default to undefined]
**mobile_friction_rate** | **number** |  | [default to undefined]
**mobile_scroll_depth** | **number** |  | [default to undefined]
**desktop_sessions** | **number** |  | [default to undefined]
**desktop_friction_rate** | **number** |  | [default to undefined]
**desktop_scroll_depth** | **number** |  | [default to undefined]
**signal_rates** | [**{ [key: string]: AvgPositionsValue; }**](AvgPositionsValue.md) |  | [default to undefined]
**issues** | **Array&lt;string&gt;** | friction_hotspot, friction_regressed, mobile_gap, ai_visitors_leave, script_errors, shallow_scroll | [default to undefined]
**priority** | **number** | Visitors who hit a frustration signal, search and AI visitors counted twice | [default to undefined]

## Example

```typescript
import { ClarityPageResponse } from 'flowhunt';

const instance: ClarityPageResponse = {
    sessions,
    friction_rate,
    frustrated_sessions,
    scroll_depth,
    active_seconds,
    engagement_seconds,
    pages_per_session,
    url,
    previous_sessions,
    previous_friction_rate,
    organic_sessions,
    ai_sessions,
    ai_active_seconds,
    other_active_seconds,
    mobile_sessions,
    mobile_friction_rate,
    mobile_scroll_depth,
    desktop_sessions,
    desktop_friction_rate,
    desktop_scroll_depth,
    signal_rates,
    issues,
    priority,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
