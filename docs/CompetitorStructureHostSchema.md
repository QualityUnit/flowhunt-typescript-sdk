# CompetitorStructureHostSchema

Latest structural summary for one scoped host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **string** |  | [default to undefined]
**is_own_domain** | **boolean** |  | [default to undefined]
**has_data** | **boolean** |  | [default to undefined]
**day** | **string** |  | [optional] [default to undefined]
**url_total** | **number** |  | [default to undefined]
**section_count** | **number** |  | [default to undefined]
**max_depth** | **number** |  | [optional] [default to undefined]
**median_section_urls** | **number** |  | [optional] [default to undefined]
**p90_section_urls** | **number** |  | [optional] [default to undefined]
**top5_share** | **number** |  | [optional] [default to undefined]
**root_share** | **number** |  | [optional] [default to undefined]
**directories_truncated** | **boolean** |  | [default to undefined]

## Example

```typescript
import { CompetitorStructureHostSchema } from 'flowhunt';

const instance: CompetitorStructureHostSchema = {
    host,
    is_own_domain,
    has_data,
    day,
    url_total,
    section_count,
    max_depth,
    median_section_urls,
    p90_section_urls,
    top5_share,
    root_share,
    directories_truncated,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
