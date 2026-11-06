# IndexNowKeyFileResponse

Whether the domain is actually serving its IndexNow key file.  The fetched body is deliberately absent: the request targets a host the customer named, so echoing the response back would make this a way to read arbitrary content through our network.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**status** | **string** |  | [default to undefined]
**message** | **string** |  | [default to undefined]
**http_status** | **number** |  | [optional] [default to undefined]
**checked_url** | **string** |  | [default to undefined]

## Example

```typescript
import { IndexNowKeyFileResponse } from 'flowhunt';

const instance: IndexNowKeyFileResponse = {
    status,
    message,
    http_status,
    checked_url,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
