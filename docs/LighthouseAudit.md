# LighthouseAudit

One failed audit with bounded evidence safe for display and agents.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**description** | **string** |  | [default to undefined]
**display_value** | **string** |  | [optional] [default to undefined]
**score** | **number** |  | [optional] [default to undefined]
**savings_ms** | **number** |  | [optional] [default to undefined]
**savings_bytes** | **number** |  | [optional] [default to undefined]
**evidence** | **Array&lt;{ [key: string]: LighthouseAuditEvidenceInnerValue; }&gt;** |  | [optional] [default to undefined]

## Example

```typescript
import { LighthouseAudit } from 'flowhunt';

const instance: LighthouseAudit = {
    id,
    title,
    description,
    display_value,
    score,
    savings_ms,
    savings_bytes,
    evidence,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
