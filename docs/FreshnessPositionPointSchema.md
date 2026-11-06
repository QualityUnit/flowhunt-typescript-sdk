# FreshnessPositionPointSchema

One cited URL as one engine placed it: page age against citation rank.  One dot per (URL, engine), because the same page is routinely cited first by one engine and tenth by another.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **string** |  | [default to undefined]
**host** | **string** |  | [default to undefined]
**age_days** | **number** |  | [default to undefined]
**band** | **string** |  | [default to undefined]
**position** | **number** |  | [default to undefined]
**citations** | **number** |  | [default to undefined]
**provider** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**checked_days_ago** | **number** |  | [optional] [default to 0]

## Example

```typescript
import { FreshnessPositionPointSchema } from 'flowhunt';

const instance: FreshnessPositionPointSchema = {
    url,
    host,
    age_days,
    band,
    position,
    citations,
    provider,
    is_own_domain,
    checked_days_ago,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
