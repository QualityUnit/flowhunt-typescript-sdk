# MmmModelCreateRequest

Represent MmmModelCreateRequest values.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  | [default to undefined]
**purpose** | [**MmmPurpose**](MmmPurpose.md) | Inferred from outcome when omitted. | [optional] [default to undefined]
**outcome** | [**MmmOutcome**](MmmOutcome.md) |  | [default to undefined]
**currency** | **string** |  | [default to undefined]
**history_start** | **string** |  | [default to undefined]
**history_end** | **string** |  | [default to undefined]
**channel_mapping** | [**Array&lt;MmmChannelMapping&gt;**](MmmChannelMapping.md) |  | [default to undefined]
**experimental** | **boolean** |  | [optional] [default to false]
**organic_channel_keys** | **Array&lt;string&gt;** |  | [optional] [default to undefined]
**goal** | [**MmmConversionGoal**](MmmConversionGoal.md) |  | [optional] [default to undefined]

## Example

```typescript
import { MmmModelCreateRequest } from 'flowhunt';

const instance: MmmModelCreateRequest = {
    name,
    purpose,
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
