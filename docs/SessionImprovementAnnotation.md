# SessionImprovementAnnotation

One \"the agent should have done X instead\" note left on a session.  Appended when a user asks to improve the responsible agent\'s prompt from this conversation (issue #6570). Kept on the session so a flagged conversation stays flagged for later audits — including when the suggester returned nothing and no prompt was ever applied.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**annotation** | **string** |  | [default to undefined]
**user_id** | **string** |  | [default to undefined]
**created_at** | **string** |  | [default to undefined]
**applied_version_nr** | **number** |  | [optional] [default to undefined]
**applied_agent_id** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { SessionImprovementAnnotation } from 'flowhunt';

const instance: SessionImprovementAnnotation = {
    annotation,
    user_id,
    created_at,
    applied_version_nr,
    applied_agent_id,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
