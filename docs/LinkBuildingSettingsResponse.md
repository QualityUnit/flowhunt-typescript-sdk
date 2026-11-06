# LinkBuildingSettingsResponse

One domain\'s link building switch, policy and counters.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **boolean** |  | [default to undefined]
**policy** | [**LinkPolicySchema**](LinkPolicySchema.md) |  | [default to undefined]
**connected_platform** | **string** |  | [optional] [default to undefined]
**rule_count** | **number** |  | [optional] [default to 0]
**resources_with_links** | **number** |  | [optional] [default to 0]
**links_written** | **number** |  | [optional] [default to 0]
**apply_platforms** | **Array&lt;string&gt;** | E-shop platforms link building can write into today | [optional] [default to undefined]
**connected_eshop_platforms** | **Array&lt;string&gt;** | E-shop platforms this domain has connected, writable or not | [optional] [default to undefined]

## Example

```typescript
import { LinkBuildingSettingsResponse } from 'flowhunt';

const instance: LinkBuildingSettingsResponse = {
    enabled,
    policy,
    connected_platform,
    rule_count,
    resources_with_links,
    links_written,
    apply_platforms,
    connected_eshop_platforms,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
