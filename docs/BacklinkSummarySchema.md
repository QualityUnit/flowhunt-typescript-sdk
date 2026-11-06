# BacklinkSummarySchema

Domain-wide backlink counts and issue breakdown.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**total** | **number** |  | [default to undefined]
**pending** | **number** |  | [default to undefined]
**active** | **number** |  | [default to undefined]
**lost** | **number** |  | [default to undefined]
**not_found** | **number** |  | [default to undefined]
**unreachable** | **number** |  | [default to undefined]
**dofollow** | **number** |  | [default to undefined]
**with_issues** | **number** |  | [default to undefined]
**issue_counts** | **{ [key: string]: number; }** |  | [default to undefined]

## Example

```typescript
import { BacklinkSummarySchema } from 'flowhunt';

const instance: BacklinkSummarySchema = {
    total,
    pending,
    active,
    lost,
    not_found,
    unreachable,
    dofollow,
    with_issues,
    issue_counts,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
