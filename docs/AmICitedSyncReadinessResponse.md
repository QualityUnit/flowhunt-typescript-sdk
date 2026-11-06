# AmICitedSyncReadinessResponse

Import progress and mart freshness for requested report windows.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**statuses** | [**Array&lt;AmICitedPlatformSyncStatusResponse&gt;**](AmICitedPlatformSyncStatusResponse.md) |  | [default to undefined]
**pending_mart_partitions** | [**Array&lt;AmICitedPendingMartPartitionResponse&gt;**](AmICitedPendingMartPartitionResponse.md) |  | [default to undefined]

## Example

```typescript
import { AmICitedSyncReadinessResponse } from 'flowhunt';

const instance: AmICitedSyncReadinessResponse = {
    statuses,
    pending_mart_partitions,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
