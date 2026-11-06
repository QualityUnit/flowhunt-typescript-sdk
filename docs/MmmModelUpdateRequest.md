# MmmModelUpdateRequest

Represent MmmModelUpdateRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**paused** | **boolean** |  | [optional] [default to undefined]
**name** | **string** |  | [optional] [default to undefined]
**outcome** | [**MmmOutcome**](MmmOutcome.md) |  | [optional] [default to undefined]
**currency** | **string** |  | [optional] [default to undefined]
**history_start** | **string** |  | [optional] [default to undefined]
**history_end** | **string** |  | [optional] [default to undefined]
**channel_mapping** | [**Array&lt;MmmChannelMapping&gt;**](MmmChannelMapping.md) |  | [optional] [default to undefined]
**experimental** | **boolean** |  | [optional] [default to undefined]
**organic_channel_keys** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmModelUpdateRequest } from 'flowhunt';

const instance: MmmModelUpdateRequest = {
    paused,
    name,
    outcome,
    currency,
    history_start,
    history_end,
    channel_mapping,
    experimental,
    organic_channel_keys,
    goal,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
