# AmICitedProviderResponse

One entry in the AmICited scraper-provider registry.  The provider registry is the canonical list of scraper-provider slugs the backend supports. The frontend uses this to render the per-prompt \"providers\" multi-select — a single source of truth so a new provider ships without a frontend change.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**slug** | **string** |  | [default to undefined]
**enabled** | **boolean** |  | [default to undefined]
**premium** | **boolean** |  | [optional] [default to false]

## Example

```typescript
import { AmICitedProviderResponse } from 'flowhunt';

const instance: AmICitedProviderResponse = {
    slug,
    enabled,
    premium,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
