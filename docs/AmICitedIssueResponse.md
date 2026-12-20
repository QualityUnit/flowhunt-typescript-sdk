# AmICitedIssueResponse

One issue of a domain.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issue_id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**fingerprint** | **string** |  | [default to undefined]
**kind** | [**IssueKind**](IssueKind.md) |  | [default to undefined]
**title** | **string** |  | [default to undefined]
**body** | **string** |  | [default to undefined]
**report** | **string** |  | [default to undefined]
**priority** | [**IssuePriority**](IssuePriority.md) |  | [default to undefined]
**effort** | [**IssueEffort**](IssueEffort.md) |  | [optional] [default to undefined]
**status** | [**IssueStatus**](IssueStatus.md) |  | [default to undefined]
**resolution** | [**IssueResolution**](IssueResolution.md) |  | [optional] [default to undefined]
**session_id** | **string** |  | [optional] [default to undefined]
**first_seen_at** | **string** |  | [default to undefined]
**last_seen_at** | **string** |  | [default to undefined]
**resolved_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [default to undefined]

## Example

```typescript
import { AmICitedIssueResponse } from 'flowhunt';

const instance: AmICitedIssueResponse = {
    issue_id,
    domain_id,
    fingerprint,
    kind,
    title,
    body,
    report,
    priority,
    effort,
    status,
    resolution,
    session_id,
    first_seen_at,
    last_seen_at,
    resolved_at,
    updated_at,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
