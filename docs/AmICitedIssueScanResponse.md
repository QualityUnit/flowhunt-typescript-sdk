# AmICitedIssueScanResponse

The domain\'s latest first-run scan, with what each stage found so far.  Stage keys, in rail order: discover, pages, speed, agent_access, ai_answers, google, agent, score. Each detail is null until its stage measured something.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**visibility_only** | **boolean** |  | [optional] [default to false]
**started_at** | **string** |  | [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**finished_at** | **string** |  | [optional] [default to undefined]
**stages** | [**Array&lt;AmICitedIssueScanStageResponse&gt;**](AmICitedIssueScanStageResponse.md) |  | [default to undefined]
**discover** | [**IssueScanDiscover**](IssueScanDiscover.md) |  | [optional] [default to undefined]
**pages** | [**IssueScanPages**](IssueScanPages.md) |  | [optional] [default to undefined]
**speed** | [**IssueScanSpeed**](IssueScanSpeed.md) |  | [optional] [default to undefined]
**agent_access** | [**IssueScanAgentAccess**](IssueScanAgentAccess.md) |  | [optional] [default to undefined]
**ai_answers** | [**AmICitedIssueScanAiAnswersResponse**](AmICitedIssueScanAiAnswersResponse.md) |  | [optional] [default to undefined]
**google** | [**IssueScanGoogle**](IssueScanGoogle.md) |  | [optional] [default to undefined]
**agent** | [**IssueScanAgent**](IssueScanAgent.md) |  | [optional] [default to undefined]
**score** | [**IssueScanScore**](IssueScanScore.md) |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedIssueScanResponse } from 'flowhunt';

const instance: AmICitedIssueScanResponse = {
    status,
    visibility_only,
    started_at,
    updated_at,
    finished_at,
    stages,
    discover,
    pages,
    speed,
    agent_access,
    ai_answers,
    google,
    agent,
    score,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
