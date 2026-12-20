# AmICitedIssuesResponse

A domain\'s sorted issues with its scan and weekly-agent state.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**issues** | [**Array&lt;AmICitedIssueResponse&gt;**](AmICitedIssueResponse.md) |  | [default to undefined]
**scan** | [**AmICitedIssueScanResponse**](AmICitedIssueScanResponse.md) |  | [optional] [default to undefined]
**weekly_agent** | [**AmICitedWeeklyAgentResponse**](AmICitedWeeklyAgentResponse.md) |  | [optional] [default to undefined]
**cms_connected** | **boolean** |  | [default to undefined]

## Example

```typescript
import { AmICitedIssuesResponse } from 'flowhunt';

const instance: AmICitedIssuesResponse = {
    issues,
    scan,
    weekly_agent,
    cms_connected,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
