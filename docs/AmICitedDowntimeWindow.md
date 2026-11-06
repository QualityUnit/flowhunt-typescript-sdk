# AmICitedDowntimeWindow

One merged stretch of site downtime inside the report window.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**started_at** | **string** |  | [default to undefined]
**ended_at** | **string** |  | [default to undefined]
**ongoing** | **boolean** | True while the site is still down. | [default to undefined]

## Example

```typescript
import { AmICitedDowntimeWindow } from 'flowhunt';

const instance: AmICitedDowntimeWindow = {
    started_at,
    ended_at,
    ongoing,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
