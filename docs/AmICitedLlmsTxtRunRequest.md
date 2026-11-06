# AmICitedLlmsTxtRunRequest

Start a free llms.txt generation for a site.  Either a domain or a sitemap URL: the flow loads ``robots.txt`` to find the sitemap when it is only given a host.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**target** | **string** | Domain or sitemap.xml URL to build an llms.txt from, e.g. \&#39;flowhunt.io\&#39; or \&#39;https://flowhunt.io/sitemap.xml\&#39;. | [default to undefined]

## Example

```typescript
import { AmICitedLlmsTxtRunRequest } from 'flowhunt';

const instance: AmICitedLlmsTxtRunRequest = {
    target,
};
```

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)
