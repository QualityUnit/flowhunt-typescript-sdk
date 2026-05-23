# ChannelTestRequest

Request body for the channel connection test endpoint.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**channel_spec** | **{ [key: string]: any; }** | Channel specification dict as stored on the project (must include &#x60;&#x60;channel_type&#x60;&#x60; and channel-specific fields). | [default to undefined]

## Example

```typescript
import { ChannelTestRequest } from 'flowhunt';

const instance: ChannelTestRequest = {
    channel_spec,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
