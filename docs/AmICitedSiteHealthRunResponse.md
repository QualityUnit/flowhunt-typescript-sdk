# AmICitedSiteHealthRunResponse

A free Website Health Check — the same shape while running and once done.  ``phase`` is what the client renders as the progress readout while ``report`` fills in one pillar at a time; ``report`` is the same document throughout, just more complete on each poll.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**run_id** | **string** |  | [default to undefined]
**workspace_id** | **string** |  | [default to undefined]
**target** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**phase** | **string** |  | [default to undefined]
**report** | [**SiteHealthReportSchema**](SiteHealthReportSchema.md) |  | [optional] [default to undefined]
**error** | **string** |  | [optional] [default to undefined]

## Example

```typescript
import { AmICitedSiteHealthRunResponse } from 'flowhunt';

const instance: AmICitedSiteHealthRunResponse = {
    run_id,
    workspace_id,
    target,
    status,
    phase,
    report,
    error,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
