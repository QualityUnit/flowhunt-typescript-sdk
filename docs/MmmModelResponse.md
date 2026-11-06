# MmmModelResponse

Represent MmmModelResponse values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [default to undefined]
**domain_id** | **string** |  | [default to undefined]
**purpose** | [**MmmPurpose**](MmmPurpose.md) |  | [default to undefined]
**experimental** | **boolean** |  | [default to undefined]
**organic_channel_keys** | **Array&lt;string&gt;** |  | [default to undefined]
**name** | **string** |  | [default to undefined]
**outcome** | **string** |  | [default to undefined]
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] [default to undefined]
**currency** | **string** |  | [default to undefined]
**status** | **string** |  | [default to undefined]
**current_version_id** | **string** |  | [default to undefined]
**history_start** | **string** |  | [default to undefined]
**history_end** | **string** |  | [default to undefined]
**channel_count** | **number** |  | [optional] [default to 0]
**created_at** | **string** |  | [default to undefined]
**last_trained_at** | **string** |  | [optional] [default to undefined]
**updated_at** | **string** |  | [default to undefined]
**channel_mapping** | [**Array&lt;MmmChannelMapping&gt;**](MmmChannelMapping.md) |  | [default to undefined]
**readiness** | [**MmmReadinessResponse**](MmmReadinessResponse.md) |  | [default to undefined]
**current_version** | [**MmmModelVersionResponse**](MmmModelVersionResponse.md) |  | [default to undefined]

## Example

```typescript
import { MmmModelResponse } from 'flowhunt';

const instance: MmmModelResponse = {
    id,
    domain_id,
    purpose,
    experimental,
    organic_channel_keys,
    name,
    outcome,
    goal,
    currency,
    status,
    current_version_id,
    history_start,
    history_end,
    channel_count,
    created_at,
    last_trained_at,
    updated_at,
    channel_mapping,
    readiness,
    current_version,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
